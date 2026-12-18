# 15: How dev mode loads server code and source maps

Ticket: [15-dev-mode](../issues/15-dev-mode.md). Light pass. Only facts that touch a build tool or an error stack trace.

Sources (read-only):

- `$V3` = `$SRC/git/nitro-v3` at `0008d73` (version `3.0.261211-rc`). Spot-checked against the npm dist (`_presets.mjs` for `nitro-dev`, `runtime/internal/vite/dev-worker.mjs:91`, `_chunks/nitro4.mjs` for `NITRO_DEV_RUNNER`).
- `$V2` = `$SRC/git/nitro-v2` (version `2.14.0`).
- `$VITE` = `$SRC/npm/vite_8.4.4/package/dist/node`.
- `$ER` = `env-runner@0.3.11` dist, at `$PROBES/dev-v3-cli/node_modules/.pnpm/env-runner@0.3.11/node_modules/env-runner/dist` (minified).
- Three new probes, copies of the ticket 12 probes. Each has a `README.md`, `dev-evidence.txt` (the curl outputs), `dev*.log`, and for v3 `hooks-dev.jsonl`:
  - `$PROBES/dev-v3-cli/` (`nitro dev`, rolldown)
  - `$PROBES/dev-v3-vite8/` (`vite dev`, plugin mode)
  - `$PROBES/dev-v2-cli/` (`nitropack dev`)

  Each copy adds three dev-only files. `server/routes/env.ts` returns the thread, the pid, `process.sourceMapsEnabled` and `Error.prepareStackTrace`. `server/plugins/capture.ts` records `error.stack` in the Nitro `error` hook, where an SDK captures. `server/routes/last.ts` returns that string and the `stack` of the same error object after the error handler ran. All runs used Node 24.22.1.

`$SRC` = `/Users/sigridh/Documents/DEV/nitro-probes/_sources`, `$PROBES` = `/Users/sigridh/Documents/DEV/nitro-probes`, `$REPO` = `/Users/sigridh/.t3/worktrees/sentry-javascript/1362bcd0-a6e90d4864f0cb39`.

## Answer

In all three setups, server code runs in a `node:worker_threads` Worker inside the dev process. It is not a separate process by default.

| | v3 `nitro dev` | v3 `vite dev` (plugin mode) | v2 `nitropack dev` |
| --- | --- | --- | --- |
| What runs | one rolldown bundle on disk, `node_modules/.nitro/dev/index.mjs` + `.map` | source modules, transformed in memory by Vite and run by a Vite `ModuleRunner` | one rollup bundle on disk, `.nitro/dev/index.mjs` + `.map` |
| Where | env-runner `node-worker` (option `devServer.runner`) | env-runner worker in the Vite process | `Worker` in the CLI process |
| Rebuild | full bundle, new worker | per-module invalidation | full bundle, new worker |
| `error.stack` at the `error` hook | bundle frames, `file://…/node_modules/.nitro/dev/index.mjs:496:8` | original frames, `…/server/utils/boom.ts:4:9` | bundle frames, `file://…/.nitro/dev/index.mjs:1686:9` |
| Who maps | nobody, unless you start Node with `--enable-source-maps` | Vite, through `Error.prepareStackTrace` | nobody, unless `--enable-source-maps` |

Nitro never calls `process.setSourceMapsEnabled` and never passes `--enable-source-maps`. In plugin mode, Vite's module runner overrides `Error.prepareStackTrace` to map frames. In both CLI modes, `NODE_OPTIONS=--enable-source-maps` reaches the worker and maps the frames correctly.

Both dev error handlers (v3 and v2) map the stack again later, for their own output, and then overwrite `error.stack` on the same error object. This occurs after the `error` hook. An SDK that captures in the hook gets the raw string.

## Findings: Nitro v3, CLI mode

### F1. `nitro dev` bundles into `node_modules/.nitro/dev/` and runs the bundle in a worker thread

The `nitro-dev` preset writes the server to `{{ buildDir }}/dev` with `sourcemap: true`, `inlineDynamicImports: true` and untraced externals. `buildDir` defaults to `node_modules/.nitro`. The dev server loads an env-runner runner. The default is `node-worker`, and `devServer.runner` or `NITRO_DEV_RUNNER` can select another one (`node-process`, `bun-process`, `deno-process`, `miniflare`, `vercel`, `netlify`, `self`). The `node-worker` runner creates a `node:worker_threads` `Worker` and gives it no `execArgv`. Each rebuild starts a new runner. In the probe, the route ran with `isMainThread: false`, in the pid of the `nitro dev` CLI. The dev map kept all 32 `sourcesContent` entries, unlike the production default.

Evidence: `$V3/src/presets/_nitro/nitro-dev.ts:5-24`; `$V3/src/config/defaults.ts:15`; `$V3/src/dev/server.ts:306-328`; `$ER/_chunks/node-worker-runner.mjs` (`new Worker(this._workerEntry, { env, workerData, transferList })`); runner list in `$ER/_chunks/server.mjs`; `$PROBES/dev-v3-cli/dev-evidence.txt` (`/env`, map counts).

Sentry relevance: the dev bundle is one file under `node_modules/`, so a build tool that writes or reads files in `.output` sees nothing in dev. Process-wide state (for example an OTel loader hook) belongs to the CLI process, not to the worker.

### F2. Raw `error.stack` in `nitro dev` points at the bundle, and nothing enables source maps

Nitro has no call to `setSourceMapsEnabled`, no `--enable-source-maps` and no `Error.prepareStackTrace` override in `$V3/src`. env-runner has none either. The probe reported `sourceMapsEnabled: false`, and `/stack` returned `boom (file:///…/node_modules/.nitro/dev/index.mjs:496:8)`. The `error` hook saw the same bundle frames.

Evidence: `grep -rn "setSourceMapsEnabled\|enable-source-maps\|prepareStackTrace"` over `$V3/src` and the nitro and env-runner dists (hits only in an unrelated `nf3` helper and in Deno/workerd compat lists); `$PROBES/dev-v3-cli/dev-evidence.txt` (`/env`, `/stack`, `atHook`).

Sentry relevance: in `nitro dev`, an SDK gets bundle line numbers. The `.map` file is on disk next to the bundle, but nothing applies it before capture.

### F3. Every app frame in `nitro dev` is under `node_modules/`, so the Sentry Node parser marks it not in-app

`filenameIsInApp` returns `false` for any path that contains `node_modules/`. The v3 dev bundle path is `<root>/node_modules/.nitro/dev/index.mjs`. So without `--enable-source-maps`, every app frame gets `in_app: false`. Context lines come from the bundle. This is from code reading. The probe did not run the Sentry SDK.

Evidence: `$REPO/packages/core/src/utils/node-stack-trace.ts:32-49`; frame paths in `$PROBES/dev-v3-cli/dev-evidence.txt`.

Sentry relevance: Nitro v3 `nitro dev` (and Nuxt with Nitro 3 in embedded mode, if it uses the same `nitro-dev` build) shows Sentry issues with no in-app frames. v2 uses `.nitro/dev/` (outside `node_modules`), so it does not have this problem.

### F4. `--enable-source-maps` reaches the dev worker and maps the frames

A worker that gets no `execArgv` inherits the `execArgv` of its parent. Node applies `NODE_OPTIONS` to the whole process. With either `NODE_OPTIONS=--enable-source-maps` or `node --enable-source-maps …/nitro/dist/cli/index.mjs dev`, the worker reported `sourceMapsEnabled: true`. `/stack` and the `error` hook both showed `boom (…/server/utils/boom.ts:4:9)` and `…/server/routes/throw.ts:7:3`, which are the correct original positions.

Evidence: `$PROBES/dev-v3-cli/dev-evidence.txt` (ports 3912 and 3913); `$ER/_chunks/node-worker-runner.mjs` (no `execArgv` option).

Sentry relevance: for `nitro dev`, the docs can tell users to set `NODE_OPTIONS=--enable-source-maps`. A Nitro module cannot set it for the worker. `process.setSourceMapsEnabled(true)` inside the worker is a possible SDK-side switch, but no probe tested it.

### F5. The dev error handler overwrites `error.stack` after the `error` hook

The generated `createNitroApp` calls `captureError` (which calls the `error` hook) in `onError` and then calls `errorHandler`. In dev, the error handler is `internal/error/dev`. It calls `loadStackTrace`, which reads the `.map` next to each `app` frame file, and then calls `Object.defineProperty(err, "stack", …)` on the error and on its `cause`. The new string starts with the message and has no `Error: ` prefix. Its frames have plain paths with no `file://`. The probe recorded the bundle stack at the hook and the mapped stack on the same object after the handler.

Evidence: `$V3/src/build/virtual/app.ts:49-77`; `$V3/src/build/virtual/error-handler.ts:15`; `$V3/src/runtime/internal/error/dev.ts:47-48`; `$V3/src/runtime/internal/error/_stack.ts:22-49`; `$V3/src/runtime/internal/error/_sourcemap.ts:71-100`; `$PROBES/dev-v3-cli/dev-evidence.txt` (`atHook` vs `afterHandler`).

Sentry relevance: the terminal and the error page show the original file, but an SDK that captures in the `error` hook does not get it. Code that reads `error.stack` later (an async event processor, or a second capture of the same error) gets a different string, without the `Error:` header line.

## Findings: Nitro v3, plugin mode

### F6. `vite dev` runs server code in an env-runner worker through a Vite `ModuleRunner`, with no bundle on disk

In plugin mode, Nitro writes `node_modules/.nitro/vite/dev-worker.mjs`. That entry imports the app's own `vite/module-runner` and Nitro's `dev-worker.mjs`. Nitro starts it with env-runner (`initEnvRunner`). Inside the worker, each Vite environment (`nitro`, `ssr`) gets a `ModuleRunner` that fetches transformed modules from the Vite dev server over a transport. The probe route ran with `isMainThread: false` in the pid of `vite dev`, and `import.meta.url` was the `.ts` source file. `node_modules/.nitro/` held only `nitro.dev.json` and `vite/dev-worker.mjs`.

The hook log of one `vite dev` session (two requests, then stop) has `build:before` and `build:config` once, `buildStart` for `client` only, and `closeBundle` per environment at shutdown. It has no `renderChunk`, `generateBundle`, `writeBundle` or Nitro `compiled`.

Evidence: `$V3/src/build/vite/_dev-worker.ts:19-45`; `$V3/src/build/vite/env.ts:139-185`; `$V3/src/runtime/internal/vite/dev-worker.mjs:82-91`, `:304`; `$PROBES/dev-v3-vite8/dev-evidence.txt`; `$PROBES/dev-v3-vite8/hooks-dev.jsonl`.

Sentry relevance: in plugin-mode dev, chunk-level plugin hooks (debug-ID injection, upload) never run for server code, and no file exists to upload. Only per-module `transform` hooks reach server code. `compiled` does not fire.

### F7. In plugin mode, Vite maps server stacks when the error is created

Nitro creates `new ModuleRunner({ transport }, evaluator, debug)` without `sourcemapInterceptor`. Vite then installs its own `Error.prepareStackTrace`, which maps frames through the module graph of the runner. It uses `process.setSourceMapsEnabled` only when `sourcemapInterceptor` is `"node"`. The probe reported `sourceMapsEnabled: false` and `prepareStackTrace: "prepareStackTrace"` (Vite's function). `/stack`, the `error` hook and the `ssr` service all showed the original files: `boom.ts:4:9`, `throw.ts:7:3`, `src/ssr-boom.ts:4:9`. Mapped frames have plain absolute paths. Frames of external modules (Nitro runtime, h3) keep `file://`. `--enable-source-maps` did not change the output.

Evidence: `$V3/src/runtime/internal/vite/dev-worker.mjs:86-91`; `$VITE/module-runner.js:1310-1315` (`interceptStackTrace`), `:1488-1495` (`enableSourceMapSupport`), `:1552` (default on unless `sourcemapInterceptor === false`); `$PROBES/dev-v3-vite8/dev-evidence.txt`.

Sentry relevance: in plugin-mode dev, the SDK gets original paths at capture time, and the frames are in-app. Vite's `prepareStackTrace` is global in the worker, so it also formats errors from SDK and dependency code there. An SDK that sets its own `Error.prepareStackTrace` would conflict with it.

## Findings: Nitro v2 delta

### V1. v2 dev bundles with rollup into `.nitro/dev/` and runs it in a worker thread without source maps

The v2 `nitro-dev` preset sets `sourceMap: true` and writes to `{{ buildDir }}/dev`. `buildDir` defaults to `.nitro`, not `node_modules/.nitro`. The dev server creates a `Worker` with `env` only (no `execArgv`), so `--enable-source-maps` reaches it the same way. Without the flag, `/stack` showed `boom (file:///…/.nitro/dev/index.mjs:1686:9)`. With `NODE_OPTIONS=--enable-source-maps`, it showed `boom.ts:4:9` and `stack.ts:7:5`. The dev map has no `sourcesContent`.

Evidence: `$V2/src/presets/_nitro/nitro-dev.ts:5-14`; `$V2/src/core/config/defaults.ts:18`; `$V2/src/core/dev-server/worker.ts:95-108`; `$PROBES/dev-v2-cli/dev-evidence.txt`.

Sentry relevance: in v2, raw dev frames are bundle frames, but they are outside `node_modules`, so Sentry keeps them in-app. The line numbers still point at the bundle.

### V2. v2 also overwrites `error.stack` after the `error` hook, and the new string is malformed

`onError` calls `captureError` (`callHookParallel("error")`) and then `errorHandler`. The v2 dev handler maps frames with `youch-core` and `source-map`, then calls `Object.defineProperty(error, "stack", …)` on the error and its `cause`. The new frames have no indent, and anonymous frames end with a stray `)`, for example `at /…/h3/dist/index.mjs:1942:43)`.

Evidence: `$V2/src/runtime/internal/app.ts:44-66`; `$V2/src/runtime/internal/error/dev.ts:66`, `:134-158`; `$PROBES/dev-v2-cli/dev-evidence.txt` (`afterHandler`).

Sentry relevance: as in F5, the hook sees the raw stack. A later reader of `error.stack` gets lines that do not start with four spaces, which some stack parsers do not accept.

## Open questions / for other tickets

- Nuxt 4 + Nitro 3 dev and Nuxt 5 dev: do they use `nitro-dev` under `node_modules/.nitro` (F3), or a Vite runner (F7)? No probe checked a host in dev.
- `devServer.runner: "miniflare"` (the `cloudflare-module` dev path): workerd has no `--enable-source-maps`. How do stacks look there?
- Does `process.setSourceMapsEnabled(true)`, called from SDK init inside the v3 dev worker, map frames of the already loaded bundle? Node docs say it affects only modules loaded later.
