# 21: In what order does code run in the built server output?

Ticket: [21-execution-order](../issues/21-execution-order.md)

## Answer

I ran 23 `node-server` variants and built 2 more for other presets. In a default Nitro v3 build, every `_libs/*` chunk of bundled ESM code and every external runs before the first module of the entry chunk. So an init file in `polyfills` runs after them. Bundled CommonJS packages are the exception. Rolldown wraps them in a lazy `require_*()` function, so they run where the importer runs, after the init.

The order in the v3 output is:

1. `_libs/*` chunks with ESM code, in first-import order. Nitro's own `fast-response` polyfill puts `_libs/h3+rou3+srvx.mjs` first.
2. Externals (traced `node_modules`), in import order.
3. Entry chunk modules: the `polyfills` modules, then the global middleware (and the bundled CJS packages it imports), then the runtime plugin modules.
4. The runtime plugin functions (`useNitroApp()`), then the server starts to listen.
5. Lazy routes and the Vite `ssr` service, on the first request that needs them.

Two methods run init before all dependency code and let an ESM loader hook see the externals: `node --import`, and an entry wrapper that calls init and then loads the original entry with `await import()`. Both work in CLI mode and in plugin mode. A static wrapper does not help: it gives the same order as `polyfills`. `strictExecutionOrder: true` passes through `rolldownConfig` and puts bundled ESM libraries after the init. Externals still run first, and the output gets about 9% larger.

There is a second limit, separate from evaluation order. Node resolves and loads every static import before it runs any module body. An init that runs inside the static graph (`polyfills`, a banner import, a package init module) can still hook CommonJS externals through `Module._load`. ESM externals are already loaded at that point, so its resolve hook never sees them.

## Setup

- Probes (new, outside the repo): `~/Documents/DEV/nitro-probes/order-v3-cli/` (`nitro@3.0.261211-rc`, `rolldown@1.5.1`), `order-v3-vite8/` (`vite@8.4.4` with rolldown 1.5.0, `vite build`), `order-v2-cli/` (`nitropack@2.14.0`). Fake packages: `order-deps/`. Node 24.22.3, pnpm 12.21.0. Each folder has a `README.md` with the variant switches.
- Every module body logs `[order] NN <label>`. The fake packages are `order-mw-esm` and `order-mw-cjs` (bundled, imported by global middleware), `order-ext-cjs` and `order-ext-esm` (external through `traceDeps`, imported by middleware), `order-plugin-esm` (imported by a runtime plugin), `order-route-esm` (imported by a lazy route), and `order-ssr-esm` (imported by the Vite `ssr` entry).
- `order-init-esm` stands in for `@sentry/node`. Its `init()` logs `>>> SENTRY INIT` and installs two hooks: a `Module._load` wrapper (as require-in-the-middle does) and a `module.registerHooks` resolve hook (as import-in-the-middle does). Each hook logs the `order-*` ids it sees. So each log shows the order, and it also shows whether a hook installed by init sees a library.
- `run-variant.sh` builds, copies `.output` to `outputs/<variant>/output`, starts `.output/server/index.mjs`, sends 2 requests, and writes `outputs/<variant>/run.log`.

Below, `P` means `~/Documents/DEV/nitro-probes` and `V3` means `P/_sources/git/nitro-v3`.

## Findings

### A. Default order (v3)

**F1. With an init file in `polyfills`, all ESM `_libs/*` chunks and all externals run before the init.**

Command: `NITRO_PRESET=node-server ORDER_POLYFILL=1 ./run-variant.sh baseline-polyfill ~/Library/pnpm/bin/pnpm exec nitro build` in `P/order-v3-cli`. Output (`P/order-v3-cli/outputs/baseline-polyfill/run.log:1-12`):

```
[order] 01 lib order-init-esm body (stands in for @sentry/node)
[order] 02 lib order-plugin-esm (bundled ESM, imported by plugin)
[order] 03 lib order-mw-esm (bundled ESM, imported by middleware)
[order] 04 lib order-ext-cjs (EXTERNAL CJS via traceDeps, imported by middleware)
[order] 05 lib order-ext-esm (EXTERNAL ESM via traceDeps, imported by middleware)
[order] 06 app order/init.mjs body (bundled init file)
[order] 07 >>> SENTRY INIT called from order/init.mjs
[order] 08 lib order-mw-cjs (bundled CJS, imported by middleware)
[order] 09 app server/middleware/order.ts module body (global middleware)
[order] 10 app server/plugins/order.ts module body (runtime plugin)
[order] 11 app runtime plugin function (useNitroApp) uses order-plugin-esm
➜ Listening on: http://localhost:47134/ (all interfaces)
```

The cause is in `outputs/baseline-polyfill/output/server/index.mjs`. Lines 2-8 are static imports of `./_libs/h3+rou3+srvx.mjs`, `./_libs/order-init-esm.mjs`, `./_libs/order-plugin-esm.mjs`, `./_libs/order-mw-esm.mjs`, `./_libs/order-mw-cjs.mjs`, `order-ext-cjs` and `order-ext-esm`. The `order/init.mjs` code starts at line 15. ES module semantics run all imports before the body. This confirms research 08 F5 in real output. `minify: true` gives the same order (`outputs/polyfill-minify/run.log`).

Sentry relevance: an init in `polyfills` runs after the code of every bundled ESM library and every external. OTel cannot patch a library that has already loaded. Orchestrion needs only its channel subscribers before the first call, so for it this order is enough, unless a library does work in its module body.

**F2. The chunk imports follow the first-import order, and Nitro's own polyfill comes before the user `polyfills`.**

`_libs/order-init-esm.mjs` (imported by the init file) is the second import, after `_libs/h3+rou3+srvx.mjs` (`index.mjs:2-3`). The h3 chunk is first because the built-in `fast-response` polyfill imports `NodeResponse` from srvx (`index.mjs:13-14`). Nitro adds that polyfill layer before the user layer: `V3/src/build/env.ts:29-30`, `:75`, `:76-81`.

Sentry relevance: the SDK's own chunk loads early, but only its module body runs early. `Sentry.init()` itself runs later, in the entry chunk.

**F3. Bundled CommonJS packages run lazily, at the place of their importer, so they run after a `polyfills` init.**

Rolldown wraps a CJS package in `__commonJSMin` and exports `require_order_mw_cjs` (`outputs/baseline-polyfill/output/server/_libs/order-mw-cjs.mjs:1-12`). The entry chunk calls it in the middleware module code (`index.mjs:319`, `var import_order_mw_cjs = require_order_mw_cjs();`). In the log, `order-mw-cjs` is line 8, after the init.

Sentry relevance: many libraries that OTel patches are CJS (`pg`, `mysql`, `ioredis`). In v3 they are bundled, so OTel require hooks cannot patch them, whatever the order is. But a build-time transform in their code runs after a `polyfills` init.

**F4. Middleware modules run before plugin modules. Plugin functions run before the server listens. Routes load on the first request.**

In all v3 default variants: middleware module body, then plugin module body, then plugin function, then `Listening on`. The lazy route and its library (`order-route-esm`) load on the first request (`baseline-polyfill/run.log:13-15`). On that request the resolve hook sees `../_libs/order-route-esm.mjs`, because a lazy route is a dynamic `import()`. This confirms research 08 F3. In v2 the plugin module runs before the middleware module (`P/order-v2-cli/outputs/plugin-only/run.log:6-7`).

Sentry relevance: init in a plugin module runs after the global middleware and all libraries it imports. It is early enough only for lazy routes.

**F5. Plugin mode (Vite 8) has the same order. The `ssr` service loads on its first request.**

`P/order-v3-vite8/outputs/baseline-polyfill/run.log:1-11` has the same pattern as F1: ESM libs and externals, then init, then the CJS lib, middleware, plugin. Only the order of the lib chunks is different (`index.mjs:2-9`). The `ssr` entry and `order-ssr-esm` load on `GET /ssr-page`, after all routes (`run.log:20-23`).

Sentry relevance: CLI mode and plugin mode need the same fix. SSR code in plugin mode loads late, so any startup init is early enough for it.

### B. Injection methods (v3)

**F6. A dynamic entry wrapper runs init before every library and lets the resolve hook see the externals.**

A module sets `nitro.options.entry` in `build:before` to a file with `import "<init>"; const mod = await import("<original entry>"); export default mod.default;` (`P/order-v3-cli/nitro.config.ts`). Rolldown moves the original entry into `_chunks/node-server.mjs`. `index.mjs` has only the init and `await import("./_chunks/node-server.mjs")` (`outputs/wrapper-dynamic/output/server/index.mjs:1-12`). Output (`outputs/wrapper-dynamic/run.log:1-13`):

```
[order] 01 lib order-init-esm body (stands in for @sentry/node)
[order] 02 app order/init.mjs body (bundled init file)
[order] 03 >>> SENTRY INIT called from order/init.mjs
[order] 04 hook ESM resolve saw ../_libs/order-plugin-esm.mjs
...
[order] 07 hook ESM resolve saw order-ext-cjs
[order] 08 hook ESM resolve saw order-ext-esm
[order] 09 lib order-plugin-esm (bundled ESM, imported by plugin)
[order] 10 lib order-mw-esm (bundled ESM, imported by middleware)
[order] 11 hook Module._load saw .../.output/server/node_modules/order-ext-cjs/index.js
[order] 12 lib order-ext-cjs (EXTERNAL CJS via traceDeps, imported by middleware)
[order] 13 lib order-ext-esm (EXTERNAL ESM via traceDeps, imported by middleware)
```

Plugin mode gives the same result (`P/order-v3-vite8/outputs/wrapper-dynamic/run.log:1-14`), and the `ssr` service still works. The same module builds for `vercel` and `cloudflare-module` too. It sees the final preset entry (`vercel.web`, `cloudflare-module`), and `index.mjs` has the top-level `await import()` (`outputs/wrapper-dynamic-vercel/build.log`, `wrapper-dynamic-vercel/server/index.mjs:11`, `wrapper-dynamic-cloudflare-module/server/index.mjs:13`). I did not run these two on their platforms. This wrapper re-exports only `default`. A Cloudflare build with named Worker exports (Durable Objects, research 08 F7) needs `export *` too.

Sentry relevance: this is the only in-bundle method where init runs before all dependency code and an ESM loader hook can see ESM externals. It works on every builder and preset, but it needs top-level `await` (unverified on workerd and on the Vercel runtime).

**F7. A static entry wrapper gives the same order as `polyfills`.**

`import "<init>"; export * from "<entry>"; export { default } from "<entry>";`: the libs and externals run first, and init is line 7 (`P/order-v3-cli/outputs/wrapper-static/run.log:1-7`, `P/order-v3-vite8/outputs/wrapper-static/run.log:1-7`).

Sentry relevance: a static wrapper does not help. Only the `import()` form changes the order.

**F8. `node --import` runs first and its hooks see everything.**

`NODE_FLAGS="--import ../../order/preload.mjs"`: the preload body and init are lines 2-3. Then the resolve hook sees `index.mjs`, every `_libs` chunk and both externals, before any of them runs (`P/order-v3-cli/outputs/import-flag/run.log:1-14`, `P/order-v3-vite8/outputs/import-flag/run.log:1-13`). Line 1 is `order-init-esm` from the project `node_modules`, not from `.output`. The preload file resolves its own copy of the SDK, because v3 bundles the SDK into `_libs`.

Sentry relevance: `--import` is the reference result, for `node-server` only. In v3 the preload file and the app use two copies of `@sentry/node` unless the SDK is in `traceDeps` (inferred, not probed with the real SDK).

**F9. A banner import of a file outside the bundle runs before the libs, and it survives `minify`. ESM externals are already loaded.**

`rolldownConfig.output.banner` returns `import "../../order/preload.mjs";` for the entry chunk only. It is line 2 of `index.mjs`, before all chunk imports, also with `minify: true` (`P/order-v3-cli/outputs/banner/output/server/index.mjs:2`, `outputs/banner-minify/output/server/index.mjs:1`). Init runs at line 3 of the log. `Module._load` sees the CJS external, but the resolve hook never sees `order-ext-esm` (`outputs/banner/run.log:1-10`).

Sentry relevance: a banner works for bundled libraries and CJS externals. It does not work for import-in-the-middle on ESM externals. The init file must also get into the output (copy or `traceDeps`).

**F10. An init module inside a package, listed in `polyfills`, gets its own `_libs` chunk and runs before the other libs.**

With `polyfills: ["order-init-esm/auto"]`, `index.mjs:3` is `import "./_libs/order-init-esm.mjs";`, and init runs at log line 3, before all other libs. `Module._load` sees `order-ext-cjs`. The resolve hook does not see `order-ext-esm` (`P/order-v3-cli/outputs/polyfill-pkg/run.log:1-8`, `P/order-v3-vite8/outputs/polyfill-pkg/run.log:1-7`). If that package module imports an app file through an alias (`#order-sentry-config`), Rolldown puts the app file into the same lib chunk, and the order stays the same (`outputs/polyfill-pkg-config/output/server/_libs/order-init-esm.mjs:26`, `run.log:1-4`). `_libs/h3+rou3+srvx.mjs` still runs first (F2).

Sentry relevance: an SDK-owned init module in `polyfills` (for example `@sentry/nitro/init` that imports the user config) runs before every other bundled library, with no runtime flag and no top-level `await`. Its limits are the same as the banner (F9). The app config file then sits in a `_libs` chunk, so `sourcemapMinify` does not empty that chunk's map (mixed sources, research 05 F11).

### C. `strictExecutionOrder`

**F11. `strictExecutionOrder: true` passes through `rolldownConfig` in both modes. Bundled ESM libs then run after init. Externals still run first.**

With `ORDER_POLYFILL=1 ORDER_STRICT=1`, the CLI output wraps 26 modules in `__esmMin` init functions (`P/order-v3-cli/outputs/polyfill-strict/output/server/index.mjs`). The log starts with both externals, then `order-init-esm`, then init, then the bundled libs (`polyfill-strict/run.log:1-11`). Vite 8 gives the same result (`P/order-v3-vite8/outputs/polyfill-strict/run.log:1-11`). The rolldown docs say: "external modules are not affected" and "Enabling this option increases bundle size" (`P/_sources/npm/rolldown_1.5.1/package/dist/shared/define-config-B7OhCYvl.d.mts:1040-1055`). Server JS outside `node_modules` grew from 94,595 to 103,482 bytes (CLI, +9.4%) and from 129,987 to 142,041 bytes (Vite 8, +9.3%). In CLI mode the plugin module ran before the middleware module (`run.log:7`, `:10`). The strict output initializes `#nitro/virtual/routing` from `#nitro/virtual/app`, after `#nitro/virtual/plugins` (`index.mjs:594-602`). I think this happens because Rolldown drops the unused `findRouteRules` import (0 matches in both outputs), but I did not confirm the cause.

Sentry relevance: strict order puts a `polyfills` init before bundled ESM libraries without a wrapper. It does not help for externals, it changes Nitro's middleware and plugin order, and it costs about 9% of size. The SDK should not set it.

### D. Load versus evaluation (Node)

**F12. ESM externals load before any module body runs. CJS externals go through `Module._load` when they run.**

In every static-graph variant (F1, F7, F9, F10), the resolve hook of init sees no static `order-*` import. It sees only dynamic imports (lazy route, `ssr` service). In the `--import` and dynamic wrapper variants, it sees all of them. `Module._load` sees `order-ext-cjs` whenever init runs before that module's turn in the evaluation order (F6, F8, F9, F10), but not in F1. Node 24.22.3.

Sentry relevance: for import-in-the-middle on ESM externals, "runs first" is not enough. The init must run before the importing graph is linked, which needs `--import` or `import()`. require-in-the-middle on CJS externals needs only an early evaluation slot.

### E. v2 delta

**F13. nitropack 2 drops an `unenv.polyfill` init without `moduleSideEffects`. With it, every dependency still runs first.**

`ORDER_POLYFILL=1` without `ORDER_SIDEFX`: no init in the output (0 matches of `order/init` in `index.mjs` and `chunks/nitro/nitro.mjs`, `P/order-v2-cli/outputs/polyfill-no-sidefx/run.log` has no init line). This confirms research 08 F12. With `moduleSideEffects`, init runs after all 6 packages, because v2 keeps them all external (`polyfill-sidefx/run.log:1-8`). A package init module (`unenv.polyfill: ["order-init-esm/auto"]` plus `moduleSideEffects`) stays external, comes first in `nitro.mjs:1`, and runs before the others. `Module._load` then sees both CJS packages (`polyfill-pkg-sidefx/run.log:1-9`). `--import` and a dynamic wrapper (through `rollup:before`, `config.input`) see everything (`import-flag/run.log:1-14`, `wrapper-dynamic/run.log:1-15`).

Sentry relevance: on v2, OTel hooks can patch dependencies (they are external), but only with `--import`, a dynamic wrapper, or a package init module plus `moduleSideEffects`. The last one still misses ESM dependencies.

## Summary table

"Yes" means the probe showed it. v3, `node-server`, CLI mode and Vite 8 plugin mode, unless the table says otherwise.

| Method | Init before bundled ESM libs | Before bundled CJS libs | `Module._load` sees CJS externals | Resolve hook sees ESM externals |
| --- | --- | --- | --- | --- |
| Runtime plugin module | no | no | no | no |
| `polyfills` app file | no | yes | no | no |
| Static wrapper | no | yes | no | no |
| `polyfills` + `strictExecutionOrder` | yes | yes | no | no |
| Package init module in `polyfills` | yes (except h3/srvx chunk) | yes | yes | no |
| Banner import of an outside file (CLI only tested) | yes | yes | yes | no |
| Dynamic wrapper (`await import()`) | yes | yes | yes | yes |
| `node --import` | yes | yes | yes | yes |

## Not done

- No run on workerd or Vercel. Top-level `await` in the wrapper entry there is unverified.
- The fake packages are not the real SDK. Double SDK copies with `--import` (F8) are inferred.
- Host frameworks (Nuxt, SolidStart, TanStack Start) were not probed.
