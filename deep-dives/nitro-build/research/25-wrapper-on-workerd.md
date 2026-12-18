# 25: Does a dynamic entry wrapper work on cloudflare-module?

Ticket: [25-wrapper-on-workerd](../issues/25-wrapper-on-workerd.md)

## Answer

Yes. The research 21 wrapper (`import "<init>"; const mod = await import("<entry>")`) starts in local workerd. It runs init before every bundled library. `fetch`, the scheduled handler and a Durable Object work. The order on workerd is the same as on Node (research 21 F6). I got no error about top-level `await` or about `import()`.

The wrapper must obey two workerd rules:

1. It must re-export every named Worker export by name. With `export default mod.default` only, Rolldown removes `$DurableObject` from the chunk. A Worker that declares the `$DurableObject` binding then does not start. `export const $DurableObject = mod.$DurableObject` fixes it. The names must be known at build time, because ES modules have no `export *` from a dynamic import.
2. The top-level `await` must settle when workerd runs the microtask queue once. An `import()` of a bundled chunk settles. A timer, `fetch()` or other I/O in the wrapper stops the Worker at startup.

The cold start did not change in a way that I could measure. All variants started in about 75 to 180 ms (median, local, noisy). The first request took about 150 to 310 ms. The spread between runs was larger than the spread between variants. The same wrapper works in plugin mode (Vite 8), and `minify: true` keeps the top-level `await`.

## Setup

- Probe (new): `~/Documents/DEV/nitro-probes/wrapper-workerd/`. It is a copy of `order-v3-cli` (research 21) with these changes: the preset is `cloudflare-module`, the markers use `console.log`, and new fake packages in `deps/` (`wk-*`) replace `order-deps`. The `order-init-esm` package used `node:module` hooks and `process.stdout`, and workerd has no module loader hooks. `wk-init` stands in for the Sentry SDK. Its `init()` logs which other `wk-*` libraries ran before it. The Cloudflare build bundles all dependencies, so the probe has no externals.
- Plugin mode copy: `~/Documents/DEV/nitro-probes/wrapper-workerd-vite8/` (`vite@8.4.4`, `vite build`).
- Versions: `nitro@3.0.261211-rc`, `rolldown@1.5.1`, `wrangler@4.170.0`, `workerd 2026-11-29` (`@cloudflare/workerd-darwin-arm64@1.20261129.1`), Node 24.22.3, pnpm 12.21.0. `compatibility_date: 2026-12-01`.
- `run-variant.sh` builds, copies `.output` to `outputs/<variant>/output` and runs `wrangler dev --config server/wrangler.json` on the copy (local workerd, no login, no deploy). It sends `GET /`, a scheduled event and `GET /do`, then stops the process group. With `no_bundle: true`, Wrangler adds no `/__scheduled` route, so the script uses the Local Explorer API (`POST /cdn-cgi/local/explorer/api/local/scheduled?worker=<name>`).
- `GET /do` calls the `$DurableObject` binding (declared with `WK_DO=1`). Nitro's `$DurableObject.fetch` calls `nitroApp.fetch`, so the route list runs again inside the Durable Object.
- Wrapper module: a Nitro module sets `nitro.options.entry` in `build:before`, as in research 21. The original entry is `nitro/dist/presets/cloudflare/runtime/cloudflare-module`. Nitro did not swap in `#nitro/virtual/cloudflare-server-entry`, because the app has no `serverEntry` (`W/outputs/wrapper-dynamic/build.log:2`, `V3/src/presets/cloudflare/entry-exports.ts:8-10`).

Below, `P` means `~/Documents/DEV/nitro-probes`, `W` means `P/wrapper-workerd`, `V3` means `P/_sources/git/nitro-v3`, and `WD` means `cloudflare/workerd` at commit `7eef6fae3a32acd7063619ef211bb18420e31c48`.

Every `run.log` line number below is from the file with ANSI color codes removed (`sed 's/\x1b\[[0-9;]*m//g'`).

## Findings

### A. Does it start, and what is the order?

**F1. With an init file in `polyfills`, workerd runs the bundled ESM libraries before init, as Node does.**

Command: `WK_POLYFILL=1 ./run-variant.sh baseline-polyfill` in `W`. Output (`W/outputs/baseline-polyfill/run.log:34-38`):

```
[order] 01 lib wk-init body (stands in for the Sentry SDK)
[order] 02 lib wk-plugin-esm (bundled ESM, imported by plugin)
[order] 03 lib wk-mw-esm (bundled ESM, imported by middleware)
[order] 04 app order/init.mjs body (bundled init file)
[order] 05 >>> SENTRY INIT called from order/init.mjs; other libs already run: lib wk-plugin-esm (...) | lib wk-mw-esm (...)
```

The bundled CJS package (`wk-mw-cjs`) runs after init, and the lazy route loads on the first request. A static wrapper (`WK_WRAPPER=static`) gives the same order (`W/outputs/wrapper-static/run.log:34-38`). This matches research 21 F1, F3 and F7. Plugin mode gives the same order (`P/wrapper-workerd-vite8/outputs/baseline-polyfill/run.log`).

Sentry relevance: on `cloudflare-module`, an init in `polyfills` or behind a static wrapper runs after every bundled ESM library, as on `node-server`.

**F2. The dynamic wrapper starts on workerd, and init runs before every library.**

Command: `WK_WRAPPER=dynamic ./run-variant.sh wrapper-dynamic` in `W`. The built `index.mjs` has the top-level `await` at line 12: `var _generated_wrapper_default = (await import("./_chunks/cloudflare-module.mjs")).default;` (`W/outputs/wrapper-dynamic/output/server/index.mjs:12`). Output (`W/outputs/wrapper-dynamic/run.log:36-40`, `:60`):

```
[order] 01 lib wk-init body (stands in for the Sentry SDK)
[order] 02 app order/init.mjs body (bundled init file)
[order] 03 >>> SENTRY INIT called from order/init.mjs; other libs already run: none
[order] 04 lib wk-plugin-esm (bundled ESM, imported by plugin)
[order] 05 lib wk-mw-esm (bundled ESM, imported by middleware)
...
[wrangler:info] Ready on http://127.0.0.1:48429
```

The log has no error and no warning about top-level `await` or `import()`. The whole graph runs before `Ready on`, so the wrapper keeps the app graph in the startup phase.

Sentry relevance: on workerd, the dynamic wrapper is the one in-bundle method that runs init before all bundled library code. The open point from research 08 F7 and research 21 F6 ("top-level `await` on workerd unverified") is now closed for local workerd.

**F3. workerd accepts a top-level `await` only if it settles after one microtask drain. I/O in the wrapper stops the Worker.**

The workerd module loader runs the main module, drains the microtask queue once, and then fails with "Top-level await in module is unsettled." if the promise is still pending (`WD src/workerd/jsg/modules.c++:386-428`). The design doc says: "workerd does not support long-lived TLA during module loading (the worker must be fully initialized before serving requests)" (`WD docs/reference/detail/legacy-module-registry.md:564-578`). An `import()` of a bundled chunk has no I/O, so it settles in that drain.

To test the limit, I added `await new Promise((r) => setTimeout(r, 1))` before the `import()` (`WK_WRAPPER=dynamic-timer`). The Worker did not start (`W/outputs/wrapper-dynamic-timer/run.log:39`, `:64`):

```
✘ [ERROR] service core:user:probe-wrapper-workerd: Uncaught Error: Disallowed operation called within global scope. Asynchronous I/O (ex: fetch() or connect()), setting a timeout, and generating random values are not allowed within global scope. ...
✘ [ERROR] The Workers runtime failed to start. ...
```

A separate rule exists for `require()`: since compatibility date 2024-12-02, a `require()` of a module with top-level `await` fails (`WD src/workerd/io/compatibility-date.capnp:630-636`). The Nitro output loads the entry as an ES module, so that rule does not apply here.

Sentry relevance: a wrapper or an init that awaits a timer, `fetch()`, a dynamic config download or random values at top level stops the Worker on Cloudflare. The wrapper can only await the `import()` of local chunks.

### B. Does it work with the module worker export shape?

**F4. `fetch` and `scheduled` work through `export default mod.default`.**

In `wrapper-dynamic`, `GET /` returned 200 with the route body, and the scheduled event returned `{"outcome":"ok"}` and ran the Nitro `cloudflare:scheduled` hook (`W/outputs/wrapper-dynamic/requests.log`, `run.log:69`). The default export is Nitro's handler object with `fetch`, `scheduled`, `email`, `queue`, `tail` and `trace` (`V3/src/presets/cloudflare/runtime/_module-handler.ts:11-120`). The wrapper passes that object unchanged.

Sentry relevance: a wrapper that re-exports `mod.default` keeps all handler types. A Sentry wrapper can also wrap that object (`withSentry(options, mod.default)`) at the same place.

**F5. A default-only wrapper drops the `$DurableObject` named export. A Worker that declares the binding then does not start.**

The `cloudflare-module` entry exports `$DurableObject` (`V3/src/presets/cloudflare/runtime/cloudflare-module.ts:8`). The baseline `index.mjs` exports it (`W/outputs/baseline-polyfill/output/server/index.mjs:470`). With the default-only wrapper, Rolldown removes it from the chunk, because the wrapper reads only `.default`. The chunk exports only `default` (`W/outputs/wrapper-dynamic/output/server/_chunks/cloudflare-module.mjs:438`).

With the binding declared (`WK_DO=1`, Nitro writes `durable_objects` and `migrations` into `server/wrangler.json`), the Worker did not start (`W/outputs/wrapper-dynamic-do/run.log:46`, `:52`, `:71`):

```
✘ [ERROR] service core:user:probe-wrapper-workerd: Uncaught TypeError: Class extends value undefined is not a constructor or null
▲ [WARNING] A DurableObjectNamespace in the config referenced the class "$DurableObject", but no such Durable Object class is exported from the worker. ...
✘ [ERROR] The Workers runtime failed to start. ...
```

The `TypeError` comes from Miniflare's dev wrapper (`__mf_do_wrapper.js`). A real deploy would fail in a different place. I did not deploy.

Sentry relevance: a Sentry entry wrapper on Cloudflare must re-export every named export of the original entry. A Durable Object, `WorkerEntrypoint` or Workflow class that the user exports through `serverEntry` breaks without it.

**F6. Named re-exports from the awaited module work. The Durable Object class is the real class, and init runs first in it too.**

Wrapper (`WK_WRAPPER=dynamic-named`): `const mod = await import(entry); export default mod.default; export const $DurableObject = mod.$DurableObject;`. The output is `export { $DurableObject, _generated_wrapper_default as default };` (`W/outputs/wrapper-dynamic-named-do/output/server/index.mjs:13-16`). The chunk keeps the class (`_chunks/cloudflare-module.mjs:460`).

Command: `WK_DO=1 WK_WRAPPER=dynamic-named ./run-variant.sh wrapper-dynamic-named-do`. The Worker started, init ran with no library before it, and `GET /do` returned 200. The Durable Object constructor ran the Nitro `cloudflare:durable:init` hook (`W/outputs/wrapper-dynamic-named-do/run.log:37-41`, `:61`, `:72`, `requests.log`). `wrangler deploy --dry-run` accepts the output, lists the `$DurableObject` binding and uploads `index.mjs` unchanged (`W/outputs/wrapper-dynamic-named-do/dry-run.log`, `cmp` of `index.mjs` and `dry-run-out/index.mjs`: identical).

Nitro knows the export names at build time. The preset re-exports `$DurableObject` and the `serverEntry` exports (`V3/src/presets/cloudflare/entry-exports.ts:14-19`). A wrapper module must read the same names. For a user `serverEntry` with `export *`, the names come from the user module, so the wrapper must find them (for example with a parse of the module or from the bundler's export list). I did not test a user `serverEntry`.

Sentry relevance: this is the working shape for Cloudflare: `await import()` plus one `export const X = mod.X` for each named export. A generic `export *` is not possible with `import()`.

### C. Cold start

**F7. The dynamic wrapper adds no startup time that I could measure locally.**

Command: `WRANGLER_SEND_METRICS=false node bench-startup.mjs 15 <variants>` in `W`. The script starts each Worker 15 times with wrangler's `unstable_startWorker` and records the time to `ready`, then to the first and second `fetch`. Two rounds, medians in ms (`W/outputs/bench-startup-round1.txt`, `bench-startup-round2.txt`):

| variant | ready (round 1 / 2) | first fetch (round 1 / 2) |
| --- | --- | --- |
| `baseline-polyfill` | 90 / 80 | 171 / 166 |
| `wrapper-static` | 92 / 84 | 230 / 168 |
| `wrapper-dynamic` | 78 / 116 | 160 / 240 |
| `wrapper-lazy` | 74 / 182 | 153 / 310 |
| `wrapper-dynamic-named-do` | 75 / - | 163 / - |

The min/max of `ready` in one variant goes from about 70 to 580 ms. Other processes ran on the machine at the same time. The wrapper adds one small module and one `import()` that settles in one microtask drain, and the app code is the same. The difference is in the noise. Cloudflare limits startup to 1 second: "A Worker must parse and execute its global scope (top-level code outside of handlers) within 1 second" (<https://developers.cloudflare.com/workers/platform/limits/>). The awaited `import()` runs during startup, so the full app graph still counts toward that limit, as without the wrapper (inferred from F2: all module bodies log before `Ready on`).

Sentry relevance: the dynamic wrapper does not make cold starts slower in a way that matters. It does not move work out of the startup limit either. Production startup time on Cloudflare was not measured (no deploy).

**F8. A wrapper without top-level `await` (lazy `import()` in each handler) also runs init first, but it moves the app graph into the first request.**

Wrapper (`WK_WRAPPER=lazy`): a default export object whose `fetch` and `scheduled` call `import(entry)` once and forward the call (`W/outputs/wrapper-lazy/output/server/index.mjs`). Init runs at startup, then `Ready on`, then the libraries, middleware and plugin bodies run on the first request (`W/outputs/wrapper-lazy/run.log:36-38`, `:54`, `:55-56`). It has two limits. It must list every handler type by hand, and it cannot export a Durable Object class without loading the entry first.

Sentry relevance: a lazy wrapper is a fallback for runtimes that reject top-level `await`. workerd does not need it, and it gives the first request the full app startup cost.

### D. Plugin mode and minify

**F9. Plugin mode (Vite 8) and `minify: true` give the same result.**

`WK_DO=1 WK_WRAPPER=dynamic-named ./run-variant.sh wrapper-dynamic-named-do` in `P/wrapper-workerd-vite8`: Vite builds the `nitro` environment, `index.mjs:13` has `var mod = await import("./_chunks/cloudflare-module.mjs");`, and `:16` exports `$DurableObject` and `default`. Init runs first, `GET /`, the scheduled event and `GET /do` work (`P/wrapper-workerd-vite8/outputs/wrapper-dynamic-named-do/build.log`, `run.log`, `requests.log`). With `WK_MINIFY=1` in CLI mode, the minified `index.mjs` keeps `const t=await import(...)` and both exports, and the order is the same (`W/outputs/wrapper-dynamic-named-do-minify/output/server/index.mjs`, `run.log`).

Sentry relevance: one wrapper module works on `cloudflare-module` in CLI mode and plugin mode, with and without minify.

### E. Fit with the Sentry Cloudflare SDK (context, not probed with the real SDK)

**F10. The Sentry Cloudflare SDK already defers init to the first request. Early load order helps it less than on Node.**

`withSentry(optionsCallback, handler)` takes options from `env`, so init runs in the handler (`packages/cloudflare/src/withSentry.ts:25-50`, context only). The orchestrion channel facade says that `publish()` and `runStores()` throw at global scope on workerd. It queues those events and flushes them after `init()` in the request handler (`packages/cloudflare/src/orchestrion-diagnostics-channel.ts:1-25`, context only). workerd has no ESM loader hooks (research 08 F11).

Sentry relevance: on Cloudflare, the wrapper gives one useful thing: a place that runs before all library module bodies and that can wrap the default handler object and the named classes. It does not give OTel loader hooks, because workerd has none. A module-scope init that needs `env` must read it from `cloudflare:workers` (research 08 F11).

## Summary table

Local workerd `2026-11-29` through `wrangler dev` 4.170.0, `cloudflare-module`, Nitro v3 CLI mode unless the table says otherwise.

| Variant | Starts | Init before bundled ESM libs | `fetch` | scheduled | `$DurableObject` binding |
| --- | --- | --- | --- | --- | --- |
| `polyfills` init | yes | no | yes | yes | yes |
| Static wrapper | yes | no | yes | yes | not tested |
| Dynamic wrapper, default only | yes | yes | yes | yes | Worker does not start |
| Dynamic wrapper + named re-export | yes | yes | yes | yes | yes |
| Same, plugin mode (Vite 8) | yes | yes | yes | yes | yes |
| Same, `minify: true` | yes | yes | yes | yes | yes |
| Dynamic wrapper + top-level timer | no | (init ran, then startup failed) | - | - | - |
| Lazy wrapper (no top-level `await`) | yes | yes (app graph on first request) | yes | yes | not possible as written |

## Not done

- No deploy. Production workerd and the startup CPU limit were not checked.
- No real Sentry SDK in the probe. `wk-init` only logs.
- No user `serverEntry` with its own named exports (Workflows, `WorkerEntrypoint`).
- No `email`, `queue` or `tail` events sent. The wrapper passes the same object, so I expect no difference (inferred).
- The new module registry (`new_module_registry` flag) has its own top-level `await` code (`WD src/workerd/jsg/modules-new.c++`). I did not test it.
