# 17a: Audit of `@sentry/nitro`, the Nitro parts of `@sentry/bundler-plugins` and `@sentry/server-runtime-injection`

Ticket: [17-sdk-audit](../issues/17-sdk-audit.md), part A. Parts B (`@sentry/nuxt`) and C (`@sentry/solidstart`, `@sentry/tanstackstart-react`) are in other files.

## Scope and method

- Repo: `$REPO` = `/Users/sigridh/.t3/worktrees/sentry-javascript/1362bcd0-a6e90d4864f0cb39`. All SDK line numbers are on `origin/develop` (`86407bb3eb`). For `packages/nitro` and `packages/bundler-plugins`, the worktree `HEAD` has the same code. For the other files I read `git show origin/develop:<path>`.
- In scope:
  - `packages/nitro` (`withSentryConfig`, `setupSentryNitroModule`).
  - The Vite and Rollup/Rolldown plugin of `packages/bundler-plugins` and its build plugin manager (debug ID injection, upload, map deletion).
  - `packages/server-runtime-injection`.
- I added one more code path, because no other part covers it: the second Nitro integration on develop. It is `sentryNitro()` from `@sentry/node/nitro` and `sentryVitePlugin` from `@sentry/node/vite`. Both use `packages/server-utils/src/nitro/{module,sourceMaps,vite}.ts`. Below I call it "the `server-utils` Nitro module". The merge agent can move these items if part B or C also reports them.
- Probes: four new folders in `~/Documents/DEV/nitro-probes/` (`$P` below). Each has a `README.md`. They use the published `@sentry/node@11.27.0` and `@sentry/nitro@11.27.0`. The Nitro code paths that I probed have no difference to `origin/develop` that matters here (`git diff 11.27.0 origin/develop` changes only comments and the runtime plugin import in these files).
  - `$P/audit17a-vite-sourcemap-undefined/`: the `../v3-vite8` app with a plugin that does what `sentryVitePlugin` does to source map options.
  - `$P/audit17a-sentry-vite-plugin/`: the `../v3-vite8` app with the real `sentryVitePlugin` from `@sentry/node/vite`.
  - `$P/audit17a-vercel-func-copies/`: `sentryNitro()` and `withSentryConfig` on the `vercel` preset with a `functionRules` copy.
  - `$P/audit17a-runtime-injection-bundled/`: `sentryNitro()` with a `sentry.server.config.ts`. Variants: Node 24 and Node 22 runs, a prerender build, a `cloudflare-module` build.
- Versions: `nitro@3.0.261211-rc`, `rolldown@1.5.1`, `vite@8.4.4`, Node 24.22.3 and 22.22.3, `sentry` CLI 0.50.0 (the CLI that `@sentry/bundler-plugins` drives).

## Summary

I found 17 candidate SDK implications. Three bugs are probe-verified and affect source maps directly:

- `sentryVitePlugin` in a Nitro app with a Vite `ssr` service breaks the map chain of the SSR code (A1).
- The same plugin puts the `ssr` build's debug ID into the final server chunk (A2).
- Both Nitro modules inject debug IDs after the `vercel` preset has copied the function dir. The copies get no debug IDs (A3).

`@sentry/nitro` has two large gaps. It adds no dependency instrumentation in Vite plugin mode (A4). Its `--import` init needs files that `.output` does not contain (A5).

| ID | Title | Type | Confidence |
| --- | --- | --- | --- |
| A1 | Nitro: `sentryVitePlugin` stops SSR server maps at `node_modules/.nitro/vite/services` | bug | probe-verified |
| A2 | Nitro: `sentryVitePlugin` gives final SSR chunks the debug ID of the `ssr` service build | bug | probe-verified |
| A3 | Nitro: debug IDs miss the vercel `.func` copies | bug | probe-verified |
| A4 | Nitro: `@sentry/nitro` adds no build-time instrumentation with the `vite` builder | gap | code-read (E2E test states it) |
| A5 | Nitro: `@sentry/nitro` init needs `node_modules` that `.output` does not ship | gap | probe-verified (layout); start failure inferred |
| A6 | Nitro: `sentryNitro()` runs `Sentry.init` during the prerender build | bug | probe-verified |
| A7 | Nitro: bundled runtime channel injection warns on every start on Node < 24.13 | bug | probe-verified |
| A8 | Nitro: no `sourcesContent` with the `rollup` builder and with Vite 7 | gap | code-read + research probe |
| A9 | Nitro: `@sentry/nitro` deletes server maps when the upload failed | bug | code-read |
| A10 | Nitro: `sourcemaps.rewriteSources` has no effect in the Nitro modules | bug | code-read |
| A11 | Nitro: `@sentry/nitro` ignores `release.inject`, `bundleSizeOptimizations` and `moduleMetadata` | gap | code-read |
| A12 | Nitro: `@sentry/nitro` uses the deprecated `rollup:before` hook on Nitro 3 | risk | probe-verified |
| A13 | Nitro: on Vercel, a user `sourcemap: true` gives pre-mapped frames | risk | code-read + research probe |
| A14 | Nitro: `sentryNitro()` init runs after bundled libraries, externals and global middleware | risk | code-read + research probe |
| A15 | Nitro: `nitro dev` errors have no in-app frames | opportunity | code-read + research probe |
| A16 | Nitro: no Sentry setup for the `cloudflare-module` preset | gap / docs | probe (build fails) |
| A17 | Nitro: the direct upload of `serverDir` has no default ignore for traced `node_modules` | risk | code-read; CLI default unverified |

## Candidate SDK implications

### A1. Nitro: `sentryVitePlugin` stops SSR server maps at `node_modules/.nitro/vite/services`

- Type: bug.
- Affected: `@sentry/node/vite` `sentryVitePlugin` (from `server-utils` `sentryNitroVitePlugins`). Plugin mode (`vite build`) and CLI mode with the `vite` builder. Nitro 3 rc. Vite 8 (rolldown), and very probably Vite 7. All presets. Only apps that have a Vite service environment (an `ssr` entry), for example a standalone Nitro app with `src/entry-server.ts`. Hosts that use this plugin get the same result.
- Evidence:
  - The plugin's Nitro module sets `nitro.options.sourcemap = undefined` when no config layer sets it: `packages/server-utils/src/nitro/vite.ts:62-70`.
  - Nitro adds `nitro:service-sourcemap` only when `nitro.options.sourcemap` is truthy: `_sources/git/nitro-v3/src/build/vite/bundler.ts:35-37`. In plugin mode, Nitro installs modules before it makes the bundler config (`src/build/vite/plugin.ts:567`, `:620`), so the plugin is never added.
  - Findings that it conflicts with: research 02 F (line 121, "the final map chains back to sources only if Nitro loads the intermediate maps, active only when `nitro.options.sourcemap` is on"), research 04 finding 4 ("an SDK Vite plugin must set `nitro.options.sourcemap`, not Vite `build.sourcemap`"), research 14 finding 3 (chaining works with `sourcemap: true`).
  - Probe `$P/audit17a-vite-sourcemap-undefined/`: final `_ssr/ssr.mjs.map` has `sources: ["../../../node_modules/.nitro/vite/services/ssr/index.js"]`. The same app with `sourcemap: true` (`$P/v3-vite8/outputs/vite-build-node-server-sourcemap-full`) has `["../../../src/ssr-boom.ts", "../../../src/entry-server.ts"]`. The real plugin gives the same result (`$P/audit17a-sentry-vite-plugin/outputs/*/_ssr/ssr.mjs.map`).
- User impact: Sentry shows frames of SSR code in the intermediate bundle `node_modules/.nitro/vite/services/ssr/index.js`, not in `src/`. The path contains `node_modules`, so the frames are probably not in-app. Server routes (`server/`) are not affected.
- Confidence: probe-verified.

### A2. Nitro: `sentryVitePlugin` gives final SSR chunks the debug ID of the `ssr` service build

- Type: bug.
- Affected: `@sentry/node/vite` `sentryVitePlugin`, and every plugin built on `_createRollupPluginInternals` with `buildTool: 'vite'`. Plugin mode, Nitro 3 rc, Vite 8. Apps with a Vite service environment.
- Evidence:
  - The main plugin has no `applyToEnvironment`, so `renderChunk` injects a debug ID snippet in every environment, `ssr` included: `packages/bundler-plugins/src/rollup/index.ts:198-201`, plugin object `:293-304`. `writeBundle` uploads each environment's output dir: `:245-285`.
  - In the `nitro` environment, `hasExistingDebugID` finds the old snippet in the re-bundled code and skips the new injection: `packages/bundler-plugins/src/rollup/debug-id-injection.ts:21-26`. Stamping and staging then read the old ID from the chunk: `packages/bundler-plugins/src/core/debug-id-upload.ts:239-264`.
  - Findings that it conflicts with: research 14 finding 3 ("inject only in the bundler run that writes `.output/server`"), research 03 F (lines 58, 119, 130: double bundling, three uploads, use `applyToEnvironment`).
  - Probe `$P/audit17a-sentry-vite-plugin/outputs/upload-false/`: `services/ssr/index.js`, its map, the final `server/_ssr/ssr.mjs` and the final `_ssr/ssr.mjs.map` all carry `26675608-1192-49eb-8f11-c9c6494a57fe`. The two maps describe different files (`src/*` versus the service file, see A1). With the default `upload: true`, `writeBundle` of the `ssr` environment and of the `nitro` environment upload both maps under that one ID (code-read).
- User impact: two different maps share one debug ID. Sentry resolves frames of `_ssr/*.mjs` against whichever map it keeps. With the service map, the lines are wrong or unmapped. With the final map, the frames stop at the service file (A1). The `ssr` maps are wasted uploads.
- Confidence: probe-verified (IDs). Server-side choice between the two maps not tested.

### A3. Nitro: debug IDs miss the vercel `.func` copies

- Type: bug.
- Affected: `@sentry/nitro` (`withSentryConfig`, `setupSentryNitroModule`, so `@sentry/solidstart` too) and `sentryNitro()` from `@sentry/node/nitro`. All modes. Nitro 3. `vercel` preset with `vercel.functionRules`, ISR routes that match a function rule, and the scheduled-tasks function.
- Evidence:
  - Both modules inject debug IDs and delete maps in a Nitro `compiled` hook, in `output.serverDir` only: `packages/nitro/src/sourceMaps.ts:20-22`, `:67`, `:79-81`, `:114`; `packages/server-utils/src/nitro/sourceMaps.ts:105-135`.
  - The `vercel` preset copies `__server.func` with `fsp.cp` in its own `compiled` hook, which runs first. Research 06 F5, research 07 F3 and F4 ("inject debug IDs and delete maps in the bundler run... If maps are deleted after `compiled`, the copied `.func` dirs keep their maps").
  - Probe `$P/audit17a-vercel-func-copies/outputs/{node,nitro}/output/functions/`: `__server.func` has 11 of 12 `.mjs` files with the snippet and 11 maps with `debugId`. `throw.func` (a full copy) has 0 snippets and 11 maps without `debugId`. `index.func` and `stack.func` are symlinks to `__server.func`, so they are correct. The result is the same for both SDKs.
- User impact: errors from functions in `functionRules`, matched ISR routes and the cron function arrive without `debug_meta`. Their frames stay unmapped. The SDK-made `hidden` maps also stay in those function dirs after upload. They deploy, but they are not public.
- Confidence: probe-verified.

### A4. Nitro: `@sentry/nitro` adds no build-time instrumentation with the `vite` builder

- Type: gap.
- Affected: `@sentry/nitro` `withSentryConfig`. Plugin mode (`vite build`) and CLI mode when Nitro picks the `vite` builder. Nitro 3. `node-server` and `vercel` presets.
- Evidence:
  - `createOrchestrionModule` returns early for `builder === 'vite'`: `packages/nitro/src/orchestrion.ts:25-27`. `@sentry/nitro` exports no Vite plugin that adds the transform (`packages/nitro/src/index.ts`).
  - The E2E test says it: "`withSentryConfig` adds the transform to Nitro CLI production builds only" (`dev-packages/e2e-tests/test-applications/nitro-3/tests/build-injection.test.ts:7-12`). The default build of that app is `vite build` (`package.json:7`).
  - Findings: research 05 F2 and F8 (v3 bundles all dependencies into `_libs`, also in the `nitro` environment), research 05 table ("v3 default: OTel cannot patch, runtime orchestrion hook cannot patch, build-time transform can").
- User impact: in a Nitro Vite app, `pg`, `generic-pool`, `ioredis`, `express` and other instrumented libraries give no spans and no captured errors from the channel integrations. Nothing warns the user.
- Confidence: code-read (and the E2E test comment).

### A5. Nitro: `@sentry/nitro` init needs `node_modules` that `.output` does not ship

- Type: gap.
- Affected: `@sentry/nitro`. All modes. Nitro 3. All Node presets. The documented init path is `NODE_OPTIONS='--import ./instrument.mjs'` or `--import @sentry/nitro/import` (`dev-packages/e2e-tests/test-applications/nitro-3/package.json:9-10`, `packages/nitro/package.json:30-32`).
- Evidence:
  - `setupSentryNitroModule` adds no `traceDeps` entry and does not copy the init file: `packages/nitro/src/config.ts:26-41`.
  - Probe `$P/audit17a-vercel-func-copies/outputs/nitro-node-server/output/server/`: no `node_modules` dir. `_libs/sentry__core.mjs` and `_libs/@sentry/nitro.mjs` are bundled copies. `instrument.mjs` and `@sentry/nitro` resolve only from the project `node_modules`.
  - Findings: research 05 F2 and F4 (Nitro v3 does not keep `@sentry/*` external; the Nuxt SDK adds `@sentry/server-runtime-injection` to `traceDeps`), research 21 F8 (lines 114-116: the preload resolves its own SDK copy, so the app has two copies), research 22 F4 (Vercel runs `NODE_OPTIONS=--import` only if the file is in the function dir).
- User impact: a deploy that ships only `.output` (Docker image, Vercel function, other hosts) cannot start with the `--import` flag (`ERR_MODULE_NOT_FOUND`), or the user drops the flag and has no init. When the flag works, the process has two copies of `@sentry/core`: one from `node_modules` and one in `_libs`. They share state only when their versions are equal.
- Confidence: probe-verified for the output layout. The start failure is inferred, not run.

### A6. Nitro: `sentryNitro()` runs `Sentry.init` during the prerender build

- Type: bug.
- Affected: `sentryNitro()` from `@sentry/node/nitro`, and the Nitro module of `sentryVitePlugin` (same `createSentryNitroModule`). Nitro 3. All modes. Apps that prerender at least one route.
- Evidence:
  - `setup` registers the runtime plugin, which imports `sentry.server.config.*`, on every Nitro instance. Only the source map hook checks `preset === 'nitro-prerender'`: `packages/server-utils/src/nitro/module.ts:119-136`, `:194-210`; guard only in `packages/server-utils/src/nitro/sourceMaps.ts:70-77`.
  - Findings: research 16 F (line 52: "Other Nitro-based SDKs need the same guard", the Nuxt SDK has one), F (line 94: the change must happen per instance in `setup`).
  - Probe `$P/audit17a-runtime-injection-bundled/build-prerender.log:23-30`: after "Initializing prerenderer", the log has "Initializing Sentry: process: 62375, thread: worker-1" and the integration setup.
- User impact: with a real DSN, every `nitro build` sends transactions, sessions and errors for the prerender requests, from the build machine, into the production project.
- Confidence: probe-verified.

### A7. Nitro: bundled runtime channel injection warns on every start on Node < 24.13

- Type: bug.
- Affected: `sentryNitro()` with a `sentry.server.config.*` that imports `@sentry/node`, and any Nitro 3 app that calls `Sentry.init` from bundled code. Node 20, Node 22 and Node 24 before 24.13. `node-server` and `vercel` (Vercel `nodejs22.x`).
- Evidence:
  - The module imports the server config into the bundle: `packages/server-utils/src/nitro/module.ts:194-210`. The `NodeClient` constructor calls `registerDiagnosticsChannelInjection()`: `packages/node/src/sdk/client.ts:101-106`.
  - On the `Module.register` path, the bundled copy looks for `hook.js` next to itself, falls back to the package name, and then warns without `debug`: `packages/server-runtime-injection/src/register.ts:309-336`, `:350-364`. The package README says it "must be kept external": `packages/server-runtime-injection/README.md:21`. Nuxt does this with `traceDeps` (`packages/nuxt/src/vite/utils.ts:263-265`). `@sentry/nitro` and the `server-utils` module do not.
  - Findings: research 05 F2 and F4 (Nitro v3 bundles `@sentry/*`).
  - Probe `$P/audit17a-runtime-injection-bundled/run-node22.log`: "[Sentry] Channel-based integrations will not record spans: your deployment is missing a file from `@sentry/server-runtime-injection` (Cannot find package ...)". With Node 24.22.3 (`run.log`), registration works through `Module.registerHooks()`.
- User impact: an always-on warning at every server start tells the user that the deploy is broken. On Nitro v3 the warning is mostly wrong, because the build-time transform covers the bundled libraries. Traced externals (native packages, `traceDeps`) lose runtime instrumentation.
- Confidence: probe-verified.

### A8. Nitro: no `sourcesContent` with the `rollup` builder and with Vite 7

- Type: gap.
- Affected: `@sentry/nitro`, the `server-utils` Nitro module, and `sentryVitePlugin` in Nitro apps. CLI mode with `builder: 'rollup'`, and plugin mode with Vite 7. Nitro 3. All presets.
- Evidence:
  - The SDKs set only `experimental.sourcemapMinify = false`: `packages/nitro/src/sourceMaps.ts:225-229`, `packages/server-utils/src/nitro/sourceMaps.ts:100-103`, `packages/server-utils/src/nitro/vite.ts:63`. None sets `sourcemapExcludeSources: false` in `build:config`.
  - The upload does not add sources: `packages/bundler-plugins/src` has no `sourcesContent` code. The `sentry` CLI 0.50.0 dist mentions `sourcesContent` only in a troubleshooting text ("js_missing_sources_content").
  - Findings: research 04 finding 7 (rollup builder: always `true`; Vite 7: `true` in the first `defu` argument, user value loses), research 14 finding 1 ("With Vite 7 it must also fix `sourcemapExcludeSources` in `build:config`").
- User impact: frames resolve to the original file and line, but Sentry shows no source context lines.
- Confidence: code-read for the SDK. The map content is probe-verified in research 14.

### A9. Nitro: `@sentry/nitro` deletes server maps when the upload failed

- Type: bug.
- Affected: `@sentry/nitro` (and `@sentry/solidstart` through `setupSentryNitroModule`). All modes. Nitro 3.
- Evidence:
  - After `uploadSourcemaps`, the module calls `deleteArtifacts()` when the `upload` option is on, not when the upload worked: `packages/nitro/src/sourceMaps.ts:71-81`. `deleteArtifacts` does not check a result: `packages/bundler-plugins/src/core/build-plugin-manager.ts:1038-1074`. A failed upload does not throw by default (`handleRecoverableError(e, false)`, `:877-884`, `:336-358`).
  - The `server-utils` module has the fix: "When an upload could run, the maps stay unless it worked": `packages/server-utils/src/nitro/sourceMaps.ts:122-130`.
  - The default glob `<serverDir>/**/*.map` also matches maps of traced packages in `<serverDir>/node_modules` (`packages/nitro/src/sourceMaps.ts:114`). The `server-utils` module skips them (`sourceMaps.ts:190-195`). Research 05 F7, research 07 F9.
- User impact: after a network or auth error during upload, the maps are gone, so the user cannot upload them by hand. Frames stay unmapped for that release.
- Confidence: code-read.

### A10. Nitro: `sourcemaps.rewriteSources` has no effect in the Nitro modules

- Type: bug.
- Affected: `@sentry/nitro`, `@sentry/solidstart` (through `setupSentryNitroModule`) and `sentryNitro()`. All modes.
- Evidence:
  - Both modules upload with `prepareArtifacts: false`: `packages/nitro/src/sourceMaps.ts:72-75`, `packages/server-utils/src/nitro/sourceMaps.ts:118-120`. The direct path passes the folders to the CLI and never calls the hook: `packages/bundler-plugins/src/core/build-plugin-manager.ts:717-765`. The hook runs only in the prepared path (`:816`) and in staging (`:915`).
  - Both modules set a default hook that turns `../../` into `./` (`packages/nitro/src/sourceMaps.ts:146`, `packages/server-utils/src/nitro/sourceMaps.ts:150-154`). It never runs.
- User impact: a user `rewriteSources` hook is ignored without a warning. Uploaded `sources` keep Nitro's relative paths, such as `../../server/api/foo.ts`.
- Confidence: code-read.

### A11. Nitro: `@sentry/nitro` ignores `release.inject`, `bundleSizeOptimizations` and `moduleMetadata`

- Type: gap.
- Affected: `@sentry/nitro` (`SentryNitroOptions = BuildTimeOptionsBase`, `packages/nitro/src/config.ts:7`). All modes.
- Evidence:
  - The module only creates a build plugin manager in `compiled` (`packages/nitro/src/sourceMaps.ts:52-81`). It passes `release` and `bundleSizeOptimizations` to it (`:148-149`), but no bundler plugin or transform runs in Nitro's build. Release injection, flag replacement (`excludeChannelInjection` and others) and module metadata happen only in `renderChunk` and `transform` of the bundler plugin (`packages/bundler-plugins/src/rollup/index.ts:115-161`, `:171-223`).
  - The option docs say the plugin injects the release (`packages/core/src/build-time-plugins/buildTimeOptionsBase.ts:385-395`).
- User impact: these options do nothing, and nothing warns. Events have no release unless `Sentry.init` or an environment variable sets it. Bundle size options do not shrink the server bundle.
- Confidence: code-read.

### A12. Nitro: `@sentry/nitro` uses the deprecated `rollup:before` hook on Nitro 3

- Type: risk.
- Affected: `@sentry/nitro` `withSentryConfig` with the `rolldown` or `rollup` builder. Nitro 3 rc.
- Evidence:
  - `packages/nitro/src/orchestrion.ts:31-37` hooks `rollup:before`. The `server-utils` module already has `onNitroBundlerConfig`, which uses `build:config` on Nitro 3 rc: `packages/server-utils/src/nitro/module.ts:267-289`.
  - Findings: research 01 F (line 58-62: "`rollup:before` is deprecated... Do not use `rollup:before`"), research 09 finding 2 (deprecation warning; skipped for `rspack` and `bun`).
  - Probe `$P/audit17a-vercel-func-copies/build-nitro.log:26`: "[nitro] WARN The rollup:before hook is deprecated. Use build:config instead". `build-node.log` (`sentryNitro()`) has no such line.
- User impact: a deprecation warning on every build. When Nitro removes the shim, the dependency instrumentation stops without an error.
- Confidence: probe-verified.

### A13. Nitro: on Vercel, a user `sourcemap: true` gives pre-mapped frames

- Type: risk.
- Affected: `@sentry/nitro` and `sentryNitro()` when the user sets `sourcemap: true`. Nitro 3. `vercel` preset.
- Evidence:
  - The SDKs keep a user `sourcemap: true` and do not delete those maps by default: `packages/nitro/src/sourceMaps.ts:205-211`; `packages/server-utils/src/nitro/sourceMaps.ts:84-99`. Neither sets `vercel.functions.shouldAddSourcemapSupport`.
  - Findings: research 22 F1 to F3 (Nitro writes `shouldAddSourcemapSupport: true` for any truthy `sourcemap`; the launcher adds `--enable-source-maps`; frames become `/server/utils/thrower.ts:11:10`; `vercel.functions.shouldAddSourcemapSupport: false` turns it off), research 06 F4.
  - Probe `$P/audit17a-vercel-func-copies/outputs/*/output/functions/__server.func/.vc-config.json`: with the SDK-set `'hidden'`, the flag is also `true`, but no file has `//# sourceMappingURL` (0 of 12). So the SDK default is safe. Only a visible `sourcemap` triggers the remap.
- User impact: frames have root-relative paths like `/server/utils/thrower.ts` that exist nowhere. `ContextLines` finds nothing. Whether Sentry's debug ID processing still matches these frames is not tested (research 22 open question).
- Confidence: code-read for the SDK. The runtime effect is probe-verified in research 22.

### A14. Nitro: `sentryNitro()` init runs after bundled libraries, externals and global middleware

- Type: risk.
- Affected: `sentryNitro()` and the Nitro module of `sentryVitePlugin`. Nitro 3. All modes and presets.
- Evidence:
  - The runtime plugin imports the server config, and the module puts it first in `plugins`: `packages/server-utils/src/nitro/module.ts:194-210`.
  - Findings: research 21 "Answer" and F (line 73: "init in a plugin module runs after the global middleware and all libraries it imports"), research 08 F3, research 21 D (ESM externals are linked before any module body runs). Research 21 B, 22 F6 and 25 show a dynamic entry wrapper that runs init before all of them, on Node, Vercel and workerd.
- User impact: errors thrown while global middleware or plugin modules load are not captured. Runtime hooks do not see ESM externals that middleware imports. The build-time transform still works for bundled libraries, because they publish on channels at call time.
- Confidence: code-read. The order is probe-verified in research 21.

### A15. Nitro: `nitro dev` errors have no in-app frames

- Type: opportunity.
- Affected: `@sentry/nitro` and `sentryNitro()`. CLI mode dev (`nitro dev`). Nitro 3.
- Evidence:
  - The dev branch of `@sentry/nitro` only marks the dev server and sets tunnel defaults: `packages/nitro/src/module.ts:20-31`. No SDK code turns on source maps in the dev worker.
  - Findings: research 15 F (lines 52-68): the dev bundle is `node_modules/.nitro/dev/index.mjs`; Sentry gets bundle lines, not in-app; `process.setSourceMapsEnabled(true)` in the worker is a possible switch (not probed). Plugin-mode dev is not affected (line 96).
- User impact: during `nitro dev`, issues show no in-app frames and bundle line numbers.
- Confidence: code-read. The dev frames are probe-verified in research 15.

### A16. Nitro: no Sentry setup for the `cloudflare-module` preset

- Type: gap / docs.
- Affected: `@sentry/nitro` and `sentryNitro()`. Nitro 3. `cloudflare-module`.
- Evidence:
  - Both integrations are Node SDKs. `sentryNitro()` bundles the user's `sentry.server.config.ts` (`@sentry/node`).
  - Probe `$P/audit17a-runtime-injection-bundled/build-cloudflare.log`: the build fails with "`unenv` is not installed. It is required for Node.js compatibility (`node:inspector` import with the `cloudflare-module` preset)" and seven more errors.
  - Findings: research 25 (a dynamic entry wrapper works on workerd and can wrap the handler with `withSentry`), research 06 F9 to F12 (v3 wrangler uploads the output unchanged, so build-time debug IDs stay valid).
- User impact: a Nitro app on Cloudflare has no documented Sentry path. Adding the Node module breaks the build.
- Confidence: probe (build only).

### A17. Nitro: the direct upload of `serverDir` has no default ignore for traced `node_modules`

- Type: risk.
- Affected: `@sentry/nitro` and `sentryNitro()`. Nitro 3 `node-server` and `vercel` when packages are traced (native packages, `traceDeps`). Nitro 2 users of the same code path (Nuxt, part B) have many more traced packages.
- Evidence:
  - Injection ignores `node_modules` by default: `packages/bundler-plugins/src/core/cli.ts:166-171`. The direct upload passes `ignore: options.sourcemaps?.ignore` with no default: `packages/bundler-plugins/src/core/build-plugin-manager.ts:752-764`.
  - Findings: research 07 F9 and research 05 F7 and F13 (traced files land in `serverDir/node_modules`, can keep a `sourceMappingURL` comment without a map).
- User impact: unknown. If the CLI does not skip `node_modules` itself, uploads include third-party files without debug IDs (slower uploads, warnings).
- Confidence: code-read. I did not find the default of `sentry` CLI 0.50.0 `sourcemap upload` in its minified dist.

## Checked, no problem

- Upload point. Both Nitro modules upload in `compiled`, which exists in every mode and runs after the preset's `compiled` (research 07 F3, F5). The probe order in `audit17a-vercel-func-copies` agrees: the copies existed before the injection.
- Prerender upload. Both modules skip the source map hook for `preset === 'nitro-prerender'` (`packages/nitro/src/sourceMaps.ts:28-34`, `packages/server-utils/src/nitro/sourceMaps.ts:70-77`). Research 16 F (line 78).
- Upload folder. Both modules use `nitro.options.output.serverDir`, so `vercel` uploads from `__server.func` (research 06 F3, research 01 F line 147).
- `sourcemapMinify`. Both modules and `sentryVitePlugin` set `experimental.sourcemapMinify: false`. With rolldown and Vite 8, maps keep `sourcesContent` and `_libs` maps keep `mappings` (research 04 findings 5 and 7, research 14 finding 1). For other builders see A8.
- `'hidden'` on Nitro 3 standalone. It passes through, and the output has no `//# sourceMappingURL` (probe: 0 of 12 files in `__server.func`). Research 04 finding 2 risk (outside the public type) stays.
- Debug ID injection skips traced packages: the CLI adapter ignores `node_modules` by default (`cli.ts:166-171`).
- Hook choice in `sentryNitro()`. It uses `build:config` on Nitro 3 rc, so no deprecation warning (`build-node.log`). In plugin mode, `build:config` gets `{ builder: 'vite', rolldown }` (`nitro-v3/src/build/vite/plugin.ts:622-629`), so the orchestrion transform reaches the `nitro` environment.
- `closeBundle`. The Rollup and Vite plugin upload in `writeBundle` (`rollup/index.ts:245-285`), so the CLI-mode gap of research 07 F1 does not apply.
- `sentryVitePlugin` and the `vercel` copies. It injects in `renderChunk` of the `nitro` environment and drops map assets before the write, so the preset copies get the same debug IDs and no maps (code-read).
- `sentryVitePlugin` without a Vite service. Maps of server routes work (E2E `node-nitro-3`, `assert-vite-build.ts`). With `nitro.options.sourcemap` undefined, Vercel gets no `shouldAddSourcemapSupport` flag.
- Bundled runtime injection on Node >= 24.13 registers with `Module.registerHooks()` and does not warn (`audit17a-runtime-injection-bundled/run.log`).
- Line-1 column shift in `index.mjs`: does not occur (research 14 finding 2). No SDK workaround is necessary.
- Cloudflare output rewrites touch only `import "node:*"` and `import.meta.url` call arguments. The debug ID snippet uses neither (research 06 F9; snippet at `bundler-plugins/src/core/index.ts:97-101`).
- Rolldown debug IDs. Our plugin hashes the final chunk code (`rollup/debug-id-injection.ts:58-61`), so identical chunks share an ID across builds, as native rolldown IDs do (research 14 finding 7). This is by design. It belongs to the map item "build determinism", not to a bug.
- Nitro 2. `@sentry/nitro` needs `nitro >=3` (peer). The `server-utils` runtime plugin imports Nitro 3 virtual ids. Only part B (Nuxt 4 on nitropack 2) uses the Nitro 2 paths.
- The call-site rewriter (`bundler-plugins/src/rewriter`) runs only for component annotation and flag replacement. It has no Nitro-specific behavior.

## Not checked

- The orchestrion Vite plugin itself (`packages/server-utils/src/orchestrion/bundler/vite.ts`): whether it transforms in both the `ssr` and the `nitro` environment. The `ssr` environment keeps dependencies external (research 05 F8), so a double transform is unlikely.
- How Sentry's server picks between two uploaded maps with the same debug ID (A2).
- A real Vercel deploy of A3 and A13 with the SDK.

## For parts B and C

- Part C, `@sentry/solidstart`: it calls `setupSentryNitroModule` from `@sentry/nitro` (`packages/solidstart/src/vite/sentrySolidStart.ts:160`). It inherits A3, A8, A9, A10 and A11, and it gets no orchestrion transform from `@sentry/nitro` (see A4). Check whether its Vite plugin injects debug IDs in the `ssr` environment (A2) and whether it turns off `nitro:service-sourcemap` (A1).
- Part C, `@sentry/tanstackstart-react`: check A1 and A2 for its Vite plugin in the Nitro plugin mode, and A3 for its `compiled`-time steps on `vercel`.
- Part B, `@sentry/nuxt`: it uses `onNitroBundlerConfig` from `server-utils` and adds `@sentry/server-runtime-injection` to `traceDeps` (so A7 and A12 do not apply). Check A3 (when Nuxt injects debug IDs relative to the `vercel` copies), A10 (direct upload) and A17 (Nitro 2 traces every package into `.output/server/node_modules`).
