# 08: How a build can make Sentry init load first on the server

Ticket: [08-server-init-injection](../issues/08-server-init-injection.md)

## Answer

Nitro v3 gives five build-side ways to run code before app code. In order from earliest to latest:

1. A separate file and `node --import`. Only this runs before every module, externals included. Only `node-server` can use it, because the user writes the start command.
2. A static import at the top of `index.mjs` (banner, post-build rewrite, or a wrapper entry with `import()`). This runs before the rest of the bundle. Nitro does not do it by itself.
3. The `polyfills` option. The preset entry imports it first, on every preset, in CLI mode and plugin mode.
4. Top-level code in a Nitro runtime plugin module. It runs after the server entry, global middleware and the error handler module bodies.
5. The plugin function. It runs in `useNitroApp()`, after the whole static module graph is evaluated.

Two facts weaken "imported first means runs first" for options 2 to 4. Rolldown runs the `_libs/*` chunks that the entry imports before the entry chunk's own modules. Externals (traced `node_modules`) are static imports of the chunks, so they also run before any bundled init code. The deploy platform decides only one thing: whether a Node CLI flag is possible. `node-server` allows it. Vercel and Cloudflare do not give a start command.

## Sources and versions

- Nitro v3: `~/Documents/DEV/nitro-probes/_sources/git/nitro-v3` at `0008d73`, `package.json` version `3.0.261211-rc`. The published `nitro_3.0.261211-rc` dist has the same preset entries (spot check: `dist/presets/node/runtime/node-server.mjs:1`).
- nitropack v2: `~/Documents/DEV/nitro-probes/_sources/git/nitro-v2`, version `2.14.0`.
- `@nuxt/nitro-server` 4.7.1: `~/Documents/DEV/nitro-probes/_sources/npm/_nuxt_nitro-server_4.7.1/package/dist/index.mjs`.
- Docs: nodejs.org, rolldown.rs, developers.cloudflare.com, vercel.com, docs.sentry.io (links per finding).

Below, `V3` means `~/Documents/DEV/nitro-probes/_sources/git/nitro-v3` and `V2` means `~/Documents/DEV/nitro-probes/_sources/git/nitro-v2`.

## Findings

### A. The server entry and what loads before what (v3)

**F1. The output entry is always `index.mjs` in `output.serverDir`. The preset decides the folder and who starts it.**

- `node-server`: `.output/server/index.mjs`. Nitro's preview command is `node ./server/index.mjs`, without flags. The user writes the production start command.
- `vercel`: `.vercel/output/functions/__server.func/index.mjs`. Nitro writes `.vc-config.json` with `handler: "index.mjs"` and `launcherType: "Nodejs"`. Vercel's launcher imports the file. The user gives no command.
- `cloudflare-module`: `.output/server/index.mjs`. Nitro writes a Wrangler config with `main` pointing at `index.mjs`. workerd loads it. No Node CLI exists.

Evidence: `V3/src/build/rolldown/config.ts:64` (`entryFileNames: "index.mjs"`), `V3/src/build/vite/bundler.ts:50` (same in plugin mode), `V3/src/presets/node/preset.ts:6-10`, `V3/src/presets/vercel/preset.ts:28-34`, `V3/src/presets/vercel/build-output.ts:28-35`, `V3/src/presets/cloudflare/utils.ts:331-333`.

Sentry relevance: only `node-server` can take `--import`. The other two presets need an in-bundle method.

**F2. Every in-scope preset entry imports `#nitro/virtual/polyfills` as its first import. That virtual module imports each id in the `polyfills` option.**

The option doc says: "Modules imported for their side effects before the server entry." A preset, a Nitro module or the user can add ids. Nitro resolves the list after the `build:before` hook, so a module can still add to it in `build:before`. The virtual module is marked `moduleSideEffects: true`. Nitro v3 sets no `treeshake.moduleSideEffects` override, so the bundler keeps side-effect-only imports.

Evidence: `V3/src/presets/node/runtime/node-server.ts:1`, `V3/src/presets/vercel/runtime/vercel.node.ts:1`, `V3/src/presets/cloudflare/runtime/cloudflare-module.ts:1`, `V3/src/presets/cloudflare/runtime/_module-handler.ts:1`. The dev entries also import it: `V3/src/presets/_nitro/runtime/nitro-dev.ts`, `V3/src/runtime/internal/vite/dev-entry.mjs`. Template: `V3/src/build/virtual/polyfills.ts:3-12`. Option doc: `V3/src/types/config.ts:972-979`, `V3/docs/3.config/8.build.md:247-257`. Merge order: `V3/src/build/env.ts:65-87`, user options are the last layer (`:76-81`). Resolved after `build:before`: `V3/src/build/rolldown/build.ts:12-13`, `V3/src/build/vite/plugin.ts:617-620`.

Sentry relevance: `polyfills` is a public, preset-neutral way to put an init module before all other bundled modules of the entry chunk, in CLI mode and plugin mode, without a post-build file edit.

**F3. At source level, the v3 module graph evaluates in this order. Plugin modules come late.**

1. `#nitro/virtual/polyfills` (first import of the preset entry).
2. The preset entry's other imports: `srvx`, `crossws`, then `nitro/app` (`V3/src/runtime/internal/app.ts`).
3. `runtime/internal/app.ts` imports `#nitro/virtual/routing` before `#nitro/virtual/app` (`V3/src/runtime/internal/app.ts:11-13`, with the comment "virtual imports and user code should be imported last").
4. `#nitro/virtual/routing` statically imports all non-lazy handlers. Scanned global middleware has no `lazy` flag, so it is eager (`V3/src/scan.ts:156-165`). The server entry (`server.ts`) is an eager `/**` route (`V3/src/routing.ts:85-92`). Scanned routes and the renderer are lazy `import()` (`V3/src/scan.ts:188-190`, `V3/src/routing.ts:93-98`, template `V3/src/build/virtual/routing.ts:46-61`).
5. `#nitro/virtual/app` imports the error handler first, then `#nitro/virtual/plugins`, which imports each plugin module in `options.plugins` order (`V3/src/build/virtual/app.ts:35-38`, `:128-133`, `V3/src/build/virtual/plugins.ts:8-15`).
6. The preset entry body calls `useNitroApp()`. That creates the app and calls each plugin function in order (`V3/src/runtime/internal/app.ts:23-33`, `V3/src/build/virtual/app.ts:134-146`).

The Nitro docs confirm the server entry part: "Top-level code runs **before** runtime plugins" (`V3/docs/1.docs/6.server-entry.md:258-279`) and "Evaluates the top-level code of the server entry", then "runs runtime plugins" (`V3/docs/1.docs/50.lifecycle.md:9-16`).

Sentry relevance: `Sentry.init` at the top of a Nitro plugin module runs after the server entry, all global middleware, the error handler and every module they import. Lazy route handlers load after it. A probe should confirm this order in real output (see F5).

**F4. Plugin mode (`nitro/vite`) uses the same entry, the same `build:before` hook and the same virtual modules. The Vite SSR environment loads lazily, on the first request.**

The nitro environment bundles `nitro.options.entry` (`V3/src/build/vite/bundler.ts:39-40`). Nitro calls `build:before` before it reads the bundler config (`V3/src/build/vite/plugin.ts:616-620`). Nitro builds the `ssr` environment as a service (`V3/src/build/vite/plugin.ts:580-596`). The services template loads each service with `import()` inside `fetch()`, the first time a request needs it (`V3/src/build/virtual/services.ts:18-27`, `:36-50`). In production the import points at the service output in `buildDir/vite/services/<name>` (`V3/src/build/vite/services.ts:21-33`).

Sentry relevance: in plugin mode, all SSR environment code loads after the Nitro plugins have run. Init in a plugin or in `polyfills` is early enough for that code. The same entry methods (F2, F7, F9) work in CLI mode and plugin mode.

**F5. Code splitting and externals can run code before the first import of the entry.**

Nitro puts each bundled `node_modules` package into its own `_libs/<pkg>.mjs` chunk (`V3/src/build/chunks.ts:13-18`, `:45-56`). It uses that group in CLI mode (`V3/src/build/rolldown/config.ts:67-69`) and plugin mode (`V3/src/build/vite/bundler.ts`, `codeSplitting.groups`). Rolldown's docs for `output.strictExecutionOrder` (default `false`) say: "A module in an entry chunk runs after the common chunks that the entry imports", even when the entry imports that module first. Nitro does not set `strictExecutionOrder` (no match in `V3/src`). ES module semantics also run every static import of a file before the file's body ([ECMA-262 InnerModuleEvaluation](https://tc39.es/ecma262/#sec-innermoduleevaluation)). So externals that a chunk imports load before any bundled init code in that chunk.

Evidence: <https://rolldown.rs/reference/OutputOptions.strictExecutionOrder>.

Sentry relevance: a `polyfills` init file lands in the entry chunk, but `_libs/*` chunks that the entry statically imports (for example `_libs/pg.mjs`, if middleware imports `pg`) evaluate first. Only `--import` or a wrapper that loads the server with `import()` after init (F8) reliably comes before externals and lib chunks. The order in real output is unverified. Ticket 12 or 14 should probe it.

### B. Injection methods

**F6. Nitro runtime plugins: public and preset-neutral, but not first, and presets can put plugins ahead of yours.**

The docs say plugins run in this order: the `plugins` option in list order, then scanned `plugins/` directories (`V3/docs/1.docs/50.plugins.md:30-34`). Presets add their own plugins to the front in `build:before`. `vercel` and `cloudflare-module` do this when `tracingChannel` is on (`V3/src/presets/vercel/preset.ts:130-138`, `V3/src/presets/cloudflare/preset.ts:221-233`). The tracing resolver adds the logger plugin to the front (`V3/src/config/resolvers/tracing.ts:14-20`). Nuxt adds its `runtime-config` plugin to the front (`@nuxt/nitro-server` 4.7.1 `dist/index.mjs:1955`) and its `route-rules` plugin to the front (`:1579`). Module `setup` runs in `createNitro`, before `build:before` (`V3/src/nitro.ts:72-76`). So a plugin that a module moves to the front in `setup` or in Nuxt's `nitro:config` can lose that place in `build:before`. On Cloudflare the docs warn that plugins run at startup, where Workers allow no I/O (`V3/docs/1.docs/50.plugins.md:62-64`).

Sentry relevance: a Sentry plugin is "first among plugins" only if it moves itself to the front in a `build:before` hook that runs after the preset's. Even then it runs after the module bodies in F3.

**F7. A module can replace `nitro.options.entry` with a virtual wrapper entry. Nitro's own Cloudflare preset does this.**

`setupEntryExports` sets `nitro.options.entry` to `#nitro/virtual/cloudflare-server-entry` and writes a virtual module that re-exports the original entry, its default export and the server entry's named exports (`V3/src/presets/cloudflare/entry-exports.ts:8-20`). The preset calls it in its `build:before` hook (`V3/src/presets/cloudflare/preset.ts:149-154`). The `vercel` preset also rewrites `nitro.options.entry` in `build:before` to pick `vercel.node` or `vercel.web` (`V3/src/presets/vercel/preset.ts:118-128`). Preset hooks are part of `nitro.options.hooks`, and Nitro registers those before it installs modules (`V3/src/nitro.ts:72-76`, preset loaded as a c12 layer: `V3/src/config/loader.ts:117`, `:171-178`). Hookable calls hooks in registration order, so a module's `build:before` hook sees the final preset entry. The bundler reads `nitro.options.entry` after `build:before` in both modes (`V3/src/build/rolldown/config.ts:19`, `V3/src/build/vite/bundler.ts:40`).

A wrapper can be static (`import "./init"; export * from "<entry>"; export { default } from "<entry>"`) or dynamic (`import "./init"; const m = await import("<entry>")`). The static form has the chunk order problem of F5. The dynamic form needs top-level `await` to re-export a default export. Support for top-level `await` in a workerd module entry is unverified.

Sentry relevance: this is the public, supported way to wrap the entry in Nitro v3. It works the same in CLI mode and plugin mode, and on Cloudflare it is the place to wrap the default export handler object. Sentry's Nuxt SDK has a Rollup-plugin entry wrapper for v2 (`packages/nuxt/src/vite/addServerConfig.ts:284-340`, context only).

**F8. `node --import` runs before everything, but only the user's start command can set it.**

Node docs: `--import` preloads a module at startup. `--require` modules run before `--import` modules. "Modules are preloaded into the main thread as well as any worker threads, forked processes, or clustered processes." `--import` is in the list of options allowed in `NODE_OPTIONS`. The build can emit the init file into `.output/server/` with a bundler `emitFile` or a second input. Sentry's Nuxt SDK did this for `sentry.server.config.mjs` (context: `packages/nuxt/src/vite/addServerConfig.ts:39-41`). Nitro itself has no option for it.

Evidence: <https://nodejs.org/api/cli.html#--importmodule>, <https://nodejs.org/api/cli.html#node_optionsoptions>.

Sentry relevance: `node-server` only. It also covers Nitro dev's `node-worker` runner, because Node preloads `--import` into worker threads (the Sentry Nitro module relies on this: `packages/nitro/src/module.ts:18-26`, context only).

**F9. A bundler banner can put a static import above all other imports of `index.mjs`.**

Rolldown `output.banner` and `output.postBanner` accept a string or a function of the chunk, so a function can return text only for the entry chunk. `banner` goes in before `renderChunk`. `postBanner` goes in after minification. Nitro merges `rolldownConfig` and `rollupConfig` into its config with `defu` (`V3/src/build/rolldown/config.ts:83-87`), and a module can also change the config in the `build:config` hook (`V3/src/build/rolldown/build.ts:14`, `V3/src/build/vite/plugin.ts:623-629`). ES modules evaluate imports in source order, so a banner `import "./sentry-init.mjs"` of a separate, non-bundled file runs before the lib chunks and externals of `index.mjs`.

Evidence: <https://rolldown.rs/reference/OutputOptions.banner>, ECMA-262 link in F5.

Sentry relevance: this has the same effect as the old post-build "top-level-import" file edit in `@sentry/nuxt`, but without a file write after the build. Unverified: whether Nitro's minify step (`minify: true` or `"dce-only"`, `V3/src/build/rolldown/config.ts:73`) keeps a `banner` import, and whether the init file is copied or traced into the output. Probe it.

### C. Per deploy platform

**F10. Vercel: no CLI. `.vc-config.json` has an `environment` map. Whether `NODE_OPTIONS=--import` works on Vercel Functions is unverified.**

Nitro writes `.vc-config.json` from `nitro.options.vercel.functions`, so a user or module can set `environment` there (`V3/src/presets/vercel/build-output.ts:28-35`, `:48-50`, field doc `V3/src/presets/vercel/types.ts:95-99`). Vercel documents `NODE_OPTIONS=--experimental-require-module` as a project environment variable (<https://vercel.com/docs/functions/runtimes/node-js/advanced-node-configuration>). I found no Vercel doc that says `--import` works or fails there. Sentry's Nuxt docs say the bundled init helps "on hosts where you can't set Node CLI flags, such as Vercel or Netlify" (<https://docs.sentry.io/platforms/javascript/guides/nuxt/install/>). The Vercel entry calls `useNitroApp()` at module top level, so plugins run on cold start, not per request (`V3/src/presets/vercel/runtime/vercel.node.ts:20`).

Sentry relevance: on Vercel, use an in-bundle method (F2, F7, F9). A probe deploy could test `NODE_OPTIONS=--import` through `vercel.functions.environment`.

**F11. Cloudflare: the entry default export is a handler object. Bindings come per request or from `cloudflare:workers`.**

`createHandler` returns `{ fetch, scheduled, email, queue, tail, trace }` and calls `useNitroApp()` once at module evaluation (`V3/src/presets/cloudflare/runtime/_module-handler.ts:11-26`, `:42-120`). It sets `globalThis.__env__` per request (`:25`). Cloudflare docs: importing `env` from `cloudflare:workers` makes variables and secrets usable at top level, but "Workers do not allow I/O from outside a request context", and a client built at global scope can keep stale secret values (<https://developers.cloudflare.com/workers/runtime-apis/bindings/#importing-env-as-a-global>).

Sentry relevance: on `cloudflare-module`, "init first" means wrapping the exported handler object (F7) or setting up per request in a plugin hook. Early load order matters less here, because workerd has no ESM loader hooks.

### D. v2 delta (short, ticket 09 owns the details)

**F12. nitropack 2.14 has the same first-import slot, but fills it from unenv `polyfill` and tree-shakes side-effect-only modules outside a list.**

v2 preset entries start with `import "#nitro-internal-pollyfills"` (`V2/src/presets/node/runtime/node-server.ts:1`, `V2/src/presets/vercel/runtime/vercel.ts:1`, `V2/src/presets/cloudflare/runtime/cloudflare-module.ts:1`). The virtual module imports `env.polyfill`, which comes from `nitro.options.unenv` presets (`V2/src/rollup/config.ts:60-64`, `:348-357`). v2 treats a module as side-effect-free unless it is in Nitro's runtime dir or in `moduleSideEffects` (`V2/src/rollup/config.ts:165-182`, defaults `V2/src/core/config/defaults.ts:78-83`).

Sentry relevance: in v2 an init module in a `polyfill` slot or a plugin import must also be in `moduleSideEffects`, or Rollup can drop it. The Sentry Nuxt SDK already does this for v2 (`packages/nuxt/src/vite/addServerConfig.ts:129-137`, context only).

## Summary table

| Method | Runs before | Build decides | Platform limit | Modes |
| --- | --- | --- | --- | --- |
| `node --import` | everything, incl. externals | emit the file only | `node-server` only | all |
| Banner static import of a separate file | all imports of `index.mjs` | yes | none known | CLI, plugin |
| Wrapper entry + `import()` | all server code | yes | top-level `await` on workerd unverified | CLI, plugin |
| Wrapper entry, static | entry chunk modules, not lib chunks | yes | none | CLI, plugin |
| `polyfills` option | entry chunk modules, not lib chunks | yes | none | CLI, plugin, dev |
| Plugin module top level | lazy routes, SSR service | yes | Workers: no I/O | all |
| Plugin function | requests only | yes | Workers: no I/O | all |

## Open questions / for other tickets

- Ticket 12/14 (probes): check the real evaluation order in `.output/server/index.mjs` with `_libs/*` chunks, a `polyfills` entry, and a middleware that imports a lib. Check whether a `banner` import survives `minify`.
- Ticket 12: does `NODE_OPTIONS=--import` in `vercel.functions.environment` work on Vercel? Does top-level `await` in a wrapper entry work on workerd?
- Ticket 11 (SolidStart, TanStack Start): neither `@solidjs/start` 2.2.5 nor `@tanstack/start-plugin-core` references `nitro/vite` in its dist. Confirm that their SSR code reaches Nitro as the lazy `ssr` service of F4, and not some other way.
- Ticket 05 (externals): which packages are externals by default in v3, since externals always load before bundled init code.
- Ticket 04/07 (source maps): the `vercel` preset sets `shouldAddSourcemapSupport: true` in `.vc-config.json` when `sourcemap` is on (`V3/src/presets/vercel/build-output.ts:33`). This can change stack traces at runtime.
- Ticket 10 (Nuxt): Nuxt changes `plugins` in several places. It adds `runtime-config` to the front before it calls `nitro:config` (`dist/index.mjs:1955`, `:1993`), and it pushes `dev-errors` after `nitro:init` (`:2198`). Check the final plugin order that Nuxt gives to Nitro.
- Map candidate: `strictExecutionOrder` as a fix lever. Rolldown can keep source order across chunks at a bundle size cost. Nitro does not set it.
