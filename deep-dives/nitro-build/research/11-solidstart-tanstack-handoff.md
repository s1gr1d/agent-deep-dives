# 11: How SolidStart v1, SolidStart v2 and TanStack Start hand their build to Nitro

Ticket: [11-solidstart-tanstack-handoff](../issues/11-solidstart-tanstack-handoff.md)

## Scope and method

I read the published packages and the Nitro clone. I did not build an app. The probe tickets (13, 14) must confirm the claims marked "unverified".

Versions read:

- `@solidjs/start` 1.5.1, with `vinxi` 0.5.11 (`nitropack` ^2.11.10, `vite` ^6.4.1) and `@tanstack/server-functions-plugin` 1.121.21 + `@tanstack/directive-functions-plugin` 1.121.21 (packed for this ticket).
- `@solidjs/start` 2.2.5.
- `@tanstack/react-start` 1.170.1, which pins `@tanstack/start-plugin-core` 1.173.1 (the unpacked `_tanstack_start-plugin-core` is 1.173.1).
- `nitro` 3.0.261211-rc (npm dist) and `nitrojs/nitro` main at `0008d73` (readable source, same logic as the rc for every Nitro claim below). `nitropack` 2.14.0. `vite` 8.4.4.

Path prefix used below: `S = /Users/sigridh/Documents/DEV/nitro-probes/_sources`. Every path is `S/...` with that absolute prefix.

## Short answer

| Stack | Integration mode | Nitro | Who bundles the server last | Vite plugin sees final server output |
|---|---|---|---|---|
| SolidStart 1.5.1 | Embedded (vinxi calls `createNitro` + `build` of nitropack 2) | Required | Nitro v2 rollup, in the parent process | No. Only a Nitro module (`server.modules`) can |
| SolidStart 2.2.5 | Plugin mode (`solidStart()` + `nitro()` from `nitro/vite`) | Optional (no dependency) | Nitro v3, as the Vite `nitro` environment | Yes, a plugin that applies to the `nitro` environment |
| TanStack Start 1.170.1 (Vite) | Plugin mode (`tanstackStart()` + `nitro()`) | Optional | Nitro v3, as the Vite `nitro` environment | Yes, same as SolidStart 2 |

All three have double bundling. The host builds an SSR bundle first. Nitro then bundles that output again.

## Findings

### A. SolidStart 1.5.1 (vinxi + nitropack 2)

**A1. SolidStart 1 is a vinxi app with three Vite "routers". vinxi then runs Nitro v2 in embedded mode.**
`defineConfig()` returns `createApp()` of vinxi with the routers `public` (static), `ssr` (http, handler `entry-server`), `client` (browser) and `server-fns` (http, base `/_server`). The user's `vite` option goes into each router's plugin list, and the function form gets `{ router: "server" | "client" | "server-function" }`.
Evidence: `S/npm/_solidjs_start_1.5.1/package/config/index.js:114-333` (routers at 121-331, user plugins at 139-156, 206-223, 277-296). `S/npm/vinxi_0.5.11/package/lib/build.js:3` (`import { build, copyPublicAssets, createNitro, prerender } from "nitropack"`), `:110-322` (`createNitro`), `:394` (`build(nitro)`).
Sentry relevance: a Sentry Vite plugin added through `vite` runs three times, once per router. Nitro config reaches Nitro through the `server` key, because vinxi spreads `app.config.server` into `createNitro` (`build.js:111`).

**A2. vinxi builds each router in its own child process, then builds Nitro in the parent process.**
For a full build, vinxi calls `createRouterBuildInWorker`, which runs `node bin/cli.mjs build --router=<name>` with `sh`. After all routers, the parent process creates Nitro and builds it.
Evidence: `S/npm/vinxi_0.5.11/package/lib/build.js:97-108`, `:425-431`, `:110`, `:394`.
Sentry relevance: Vite plugin state does not survive between the client build, the SSR build and the Nitro build. In-memory hand-offs (for example a release name or a list of files to upload) do not work across them. The Nitro step never loads the user's Vite plugins.

**A3. Each Vite router build writes to `.vinxi/build/<router>/<base>`. Nitro gets the built handler file as a Nitro handler and bundles it again.**
`router.outDir` defaults to `<root>/.vinxi/build/<name>`. The server build writes to `join(router.outDir, router.base)`. vinxi reads the Vite manifest of each `http` router and gives Nitro the output file as `handlers[].handler`. The virtual module `$vinxi/chunks` imports every `c_`-prefixed chunk of the server routers, so Nitro bundles those chunks too.
Evidence: `S/npm/vinxi_0.5.11/package/lib/router-modes.js:167`, `lib/build.js:155-196` (handlers), `:770-809` (`handlerBuild`, `outDir` at 800), `lib/chunks.js:15-58`.
Sentry relevance: the files in `.vinxi/build/ssr` and `.vinxi/build/server-fns/_server` are intermediate. They are not deployed. Maps and debug IDs that a Vite plugin writes there describe code that Nitro changes again.

**A4. vinxi does not turn on Vite source maps for the server routers, and it minifies them by default.**
`handlerBuild()` sets `minify: process.env.MINIFY !== "false"`, `target: "node18"`, `ssrEmitAssets: true` and no `sourcemap`. SolidStart 1 does not set `build.sourcemap` either.
Evidence: `S/npm/vinxi_0.5.11/package/lib/build.js:784-803`. A search for `sourcemap` in `vinxi/lib` finds only the babel option of the tree-shake plugin (`lib/plugins/tree-shake.js:42`). `S/npm/_solidjs_start_1.5.1/package/config/index.js` has no `sourcemap` key.
Sentry relevance: by default, the input that Nitro bundles is minified code with no map. Nitro v2 still writes maps (`sourceMap: true` by default, see A5), but they can only point at that minified intermediate code. The SDK must turn on `build.sourcemap` in every server router to get original sources.

**A5. Nitro v2 writes source maps by default, but it does not read the maps of its input files.**
nitropack 2 has `sourceMap: true` in its defaults. Its rollup config sets `output.sourcemap: nitro.options.sourceMap` and `sourcemapExcludeSources: true`. I found no plugin in `dist/rollup/index.mjs` that loads an input file's `.map`. The `nitro:sourcemap-minify` plugin empties `mappings` for maps whose sources are all in `node_modules`.
Evidence: `S/npm/nitropack_2.14.0/package/dist/core/index.mjs:124`, `dist/rollup/index.mjs:1880-1884`, `:1606-1620`, `:2197-2198`.
Sentry relevance: even with Vite maps on (A4), the Nitro output maps stop at `.vinxi/build/...` unless something composes the two maps. Unverified by a probe: whether Rollup 4 in nitropack 2 picks up `//# sourceMappingURL` of the inputs on its own (I expect it does not).

**A6. vinxi deletes JavaScript files, maps included, from the public `assets` folder of server routers.**
After `copyPublicAssets`, vinxi removes every file in `<publicDir>/<base>/assets` of `http` routers with `target: "server"` whose name ends in `.js`, `.mjs`, `.cjs` or contains `.js.`, `.cjs.`, `.mjs.`.
Evidence: `S/npm/vinxi_0.5.11/package/lib/build.js:345-379`.
Sentry relevance: server-router `.js.map` files that `ssrEmitAssets` puts into the assets folder do not reach `.output/public`. The SDK must not look for server maps there.

**A7. vinxi exposes Nitro hooks, but the reliable entry point for SDK code is a Nitro module.**
vinxi calls app hooks around each step (`app:build:nitro:config`, `app:build:nitro:start`, `app:build:nitro:end`, `app:build:router:vite:config`, and more). These hooks live on the app object that `defineConfig()` returns, so user config cannot add to them without wrapping. Nitro modules in `server.modules` run inside `createNitro` and can use `rollup:before` and `compiled`.
Evidence: `S/npm/vinxi_0.5.11/package/lib/build.js:330`, `:393-395`, `:535-553`. `lib/app.js:52`, `:123-128`. The Sentry SDK already uses a Nitro module this way: `/Users/sigridh/.t3/worktrees/sentry-javascript/1362bcd0-a6e90d4864f0cb39/packages/solidstart/src/config/withSentry.ts:73-121`, `:149`.
Sentry relevance: for SolidStart 1, the last point where SDK code can see the final server bundle is a Nitro v2 rollup plugin or the `compiled` hook, added from a Nitro module. A Vite plugin cannot.

### B. SolidStart 2.2.5

**B1. SolidStart 2 is a Vite plugin array. It has no dependency on Nitro.**
`solidStart()` returns Vite plugins. It defines two Vite environments: `client` (out dir `dist/client`) and `ssr` (out dir `dist/server`, input `entry-server`). The package has no `nitro` or `nitropack` in `dependencies` or `peerDependencies`. Its peer is `vite: ^8 || ^9`.
Evidence: `S/npm/_solidjs_start_2.2.5/package/dist/config/index.js:52-318` (environments at 150-186), `dist/config/constants.js:15-18`, `package.json` (`dependencies`, `peerDependencies`).
Sentry relevance: the SDK cannot assume Nitro for SolidStart 2. Nitro is one deployment plugin. Netlify and Cloudflare have their own (secondary sources: [Netlify changelog](https://www.netlify.com/changelog/2026-08-06-solidstart-2-on-netlify/), [Vercel KB](https://vercel.com/kb/guide/deploying-solid-with-vercel.md)).

**B2. With Nitro, the user adds `nitro()` from `nitro/vite` after `solidStart()`. That is plugin mode.**
The SolidStart repo fixture and the Nitro example both use `plugins: [solidStart(), nitro()]`.
Evidence: GitHub `solidjs/solid-start` `apps/fixtures/basic/vite.config.ts` at `bd18300` (read with `gh api`). `S/git/nitro-v3/examples/vite-ssr-solidstart/vite.config.ts`. The official docs pages (`docs.solidjs.com/solid-start/v2/...`) returned 404 when I fetched them.
Sentry relevance: the Nitro hand-off for SolidStart 2 is the generic Nitro plugin-mode hand-off (section D). One Sentry implementation for `nitro/vite` can cover SolidStart 2 and TanStack Start.

**B3. SolidStart 2 orders its own builds in `builder.buildApp`: client first, then `ssr`.**
`config()` returns `builder: { sharedPlugins: true, buildApp }`. `buildApp` builds `client`, then `ssr`, if not built.
Evidence: `S/npm/_solidjs_start_2.2.5/package/dist/config/index.js:224-238`.
Sentry relevance: with `sharedPlugins: true`, one instance of a Sentry Vite plugin sees all environments in one process. State can pass from the client build to the server build.

**B4. Without a deployment plugin, `vite preview` imports the built server entry and calls its `default.fetch`. With Nitro, SolidStart hands preview to Nitro.**
Evidence: `S/npm/_solidjs_start_2.2.5/package/dist/config/dev-server.js:21-44` (skips when a plugin named `nitro:preview` is present). `CHANGELOG.md` 2.2.x entry "Delegate `vite preview` to Nitro when its preview plugin is active".
Sentry relevance: without Nitro, `dist/server` is the final server output and the user's own server imports it. A Sentry plugin then sees the final output in the `ssr` environment.

### C. TanStack Start 1.170.1 (Vite)

**C1. TanStack Start is a Vite plugin array with `client` and `ssr` environments. It builds them in `builder.buildApp`.**
`tanStackStartVite()` plans `client` (out dir `dist/client`) and `ssr` (out dir `dist/server`, input `virtual:tanstack-start-server-entry`). `buildApp` builds `client`, then `ssr`, then a separate provider environment only when RSC is on. It sets `builder.sharedPlugins: true`.
Evidence: `S/npm/_tanstack_start-plugin-core/package/src/vite/plugin.ts:224-240`, `src/vite/planning.ts:56-104`, `:222-259`, `src/vite/output-directory.ts:18-28`, `src/constants.ts:1-6`, `:18-24`. React passes `ssrIsProvider: true` unless RSC is on: `S/npm/_tanstack_react-start_1.170.1/package/src/plugin/vite.ts:26-50`.
Sentry relevance: same as B3. In the default React setup, the `ssr` environment holds the server function code.

**C2. Nitro is optional for TanStack Start. The docs make Nitro the path for Vite builds on Node.js, Vercel and Bun.**
The hosting guide puts `nitro()` after `tanstackStart()`. Cloudflare uses `@cloudflare/vite-plugin`, Netlify uses `@netlify/vite-plugin-tanstack-start`. TanStack Start also has an Rsbuild plugin, and Nitro main has `nitro/rsbuild` with a TanStack example.
Evidence: [TanStack Start hosting guide](https://tanstack.com/start/latest/docs/framework/react/guide/hosting). `S/git/nitro-v3/examples/vite-ssr-tss-react/vite.config.ts`. `S/npm/_tanstack_react-start_1.170.1/package/src/plugin/rsbuild.ts`. `S/git/nitro-v3/docs/4.examples/rsbuild-ssr-tss-react.md:40-52`. `S/npm/nitro_3.0.261211-rc/package/package.json:47` (`./rsbuild` export).
Sentry relevance: a Sentry TanStack integration has at least three server layouts: Nitro plugin mode, a non-Nitro Vite deployment plugin, and Rsbuild. The Nitro path is one of them.

**C3. The default server entry exports `{ fetch }`.**
Evidence: `S/npm/_tanstack_react-start_1.170.1/package/src/default-entry/server.ts:9-18`.
Sentry relevance: Nitro wraps this `fetch` as the SSR service. Init injection must run before this module is evaluated in the final Nitro bundle (ticket 08).

**C4. TanStack's post-build step (prerender, sitemap) runs in a `buildApp` hook with `order: "post"` and `enforce: "post"`, so it runs after Nitro's build.**
Vite calls the host's `builder.buildApp` just before the first `order: "post"` plugin hook. `nitro:main` is a normal plugin with a `post` hook. `tanstack-start-core:post-build` is an `enforce: "post"` plugin, so it sorts after `nitro:main`. Prerender starts `vite.preview()`.
Evidence: `S/npm/vite_8.4.4/package/dist/node/chunks/node.js:36027-36042`. `S/npm/_tanstack_start-plugin-core/package/src/vite/plugins.ts:92-110`, `src/vite/prerender.ts:34`, `:62-74`. `S/git/nitro-v3/src/build/vite/plugin.ts:338-344`.
Sentry relevance: a Sentry `buildApp` or `closeBundle` step that uploads maps can run before TanStack's prerender. That is fine for maps, but prerender then runs the built server once at build time (ticket 16). The order is from code. Unverified by a probe.

### D. The Nitro plugin-mode hand-off (SolidStart 2 and TanStack Start)

**D1. Nitro turns the host's `ssr` environment into a Nitro "service" and gives it its own output folder and source map setting.**
When the merged Vite config has `environments.ssr` with a string input, Nitro registers `services.ssr` with that entry. `createServiceEnvironment` then returns `build.sourcemap: nitro.options.sourcemap` and `build.outDir: <buildDir>/vite/services/<name>` (default `buildDir` is `node_modules/.nitro`). Nitro also auto-registers every other server-consumer environment that has a string input.
Evidence: `S/git/nitro-v3/src/build/vite/plugin.ts:580-597`, `:192-212`, `src/build/vite/env.ts:80-99`, `src/config/defaults.ts:15`. Same code in the rc: `S/npm/nitro_3.0.261211-rc/package/dist/_chunks/nitro6.mjs:880`, `:1107-1112`, `dist/_scan-watch.mjs:98-99`.
Sentry relevance: the host's `dist/server` setting and the user's top-level `build.sourcemap` probably do not apply to the `ssr` service. Nitro's `sourcemap` option (default `false` in v3) controls its maps. The Sentry TanStack SDK already relies on this (`packages/tanstackstart-react/src/vite/nitroSourceMaps.ts:64`). Unverified by a probe: which `outDir` wins after Vite merges the host's and Nitro's `config` results.

**D2. Build order in plugin mode: Nitro prepares, the host builds `client` and `ssr`, then Nitro builds the `nitro` environment through Vite.**
`nitro:prepare` (`buildApp`, `order: "pre"`) cleans the output. The host's `builder.buildApp` builds `client` and `ssr`. `nitro:main` (`buildApp`, `order: "post"`) skips built environments, runs Nitro prerender, calls the `vite:compile:before` hook, and then calls `builder.build(builder.environments.nitro)`. After that it calls `nitro.close()` and the `compiled` hook.
Evidence: `S/git/nitro-v3/src/build/vite/plugin.ts:459-476`, `:338-344`, `src/build/vite/prod.ts:31-54`, `:101-125`. rc: `S/npm/nitro_3.0.261211-rc/package/dist/_chunks/nitro6.mjs:263`. Vite order: `S/npm/vite_8.4.4/package/dist/node/chunks/node.js:36033-36041`.
Sentry relevance: a Vite plugin with `applyToEnvironment: env => env.name === "nitro"` sees the final server bundle in `generateBundle` and `writeBundle`. That is the Vite-side point for debug ID injection and upload. Preset post-bundle steps (`compiled` hook) run later (ticket 06).

**D3. Nitro v3 rc composes the service maps itself when `sourcemap` is on.**
In production builds with `nitro.options.sourcemap` set, Nitro adds `nitro:service-sourcemap`. Its `load` hook reads `<id>.map` for files under `<buildDir>/vite/services/` and returns `{ code, map }`, so the bundler chains the maps to the original sources.
Evidence: `S/git/nitro-v3/src/build/plugins/service-sourcemap.ts:8-25`, `src/build/vite/bundler.ts:35-37`. rc: `S/npm/nitro_3.0.261211-rc/package/dist/_build/common.mjs:17720-17723`, `dist/_chunks/nitro6.mjs:18`.
Sentry relevance: the Sentry TanStack SDK has its own plugin for the same job (`packages/tanstackstart-react/src/vite/nitroSourceMaps.ts:102-120`). On this rc both load hooks match the same files. Ticket 17 should check whether the SDK plugin is still needed and whether both together cause harm.

### E. Server function compilers and source maps

**E1. SolidStart 1 uses TanStack's directive compiler. It keeps the function in the SSR bundle and extracts it into a query-suffixed module for the `server-fns` router.**
SolidStart 1 builds `createTanStackServerFnPlugin` with `client`, `ssr` and `server` parts. The `ssr` replacer wraps the original function in place: `createServerReference(fn, id, hash)`. The `server` part compiles modules with the id `<file>?tsr-directive-use-server=`. In those modules the compiler removes all exports, exports only the directive functions, and runs dead code elimination. Babel generates a map with `sourceFileName: opts.filename`, where `filename` is the module id with its query.
Evidence: `S/npm/_solidjs_start_1.5.1/package/config/index.js:45-73`. `S/npm/_tanstack_server-functions-plugin_1.121.21/package/src/index.ts:141-215`. `S/npm/_tanstack_directive-functions-plugin_1.121.21/package/src/compilers.ts:47-120`, `:472-519`, `src/index.ts:121-166`.
Sentry relevance: the same function body is in two server bundles (`ssr` and `server-fns`). Both map to one source file. Unverified: whether the final `sources` entry keeps the `?tsr-directive-use-server=` query. If it does, the source path in Sentry does not match the repo file.

**E2. SolidStart 1 passes the server function manifest from the client build to the server build through a file on disk.**
The client part writes `node_modules/.tanstack-start/server-functions-manifest.json` in `generateBundle`. The `server` part reads it in `load` of the virtual manifest module and emits `import()` of each `extractedFilename`.
Evidence: `S/npm/_tanstack_server-functions-plugin_1.121.21/package/src/index.ts:45-46`, `:105-139`, `:152-201`.
Sentry relevance: this file hand-off exists because of the child processes in A2. A Sentry plugin that needs cross-router data must use the same kind of hand-off.

**E3. SolidStart 2 has its own Babel "use server" compiler. It hoists the function inside the same module and returns a source map.**
`solid-start:server-functions/compiler` (`enforce: "pre"`) runs only on modules that contain `"use server"`. In the server environment it moves each function to the module's top level as `createServerReference(id, fn)` and replaces the original with `cloneServerReference(...)`. It does not create a new module id. Babel runs with `sourceMaps: true` and `sourceFileName: id` (the id without query), and the plugin returns `{ code, map }`.
Evidence: `S/npm/_solidjs_start_2.2.5/package/dist/directives/index.js:187-222`, `dist/directives/compile.js:21-39`, `dist/directives/plugin.js:60-91`.
Sentry relevance: the server function code keeps a correct chain to the original file. The hoist moves code, but Babel keeps the original locations of the moved nodes. No query suffix appears in `sources` from this compiler.

**E4. TanStack Start's `createServerFn` compiler extracts each handler into a `?tss-serverfn-split` module in the provider environment (`ssr` by default).**
In a caller file, the compiler replaces the handler argument with `createClientRpc(id)` or `createSsrRpc(id)`. In the provider file (`<file>?tss-serverfn-split`), it keeps the handler, adds `createServerRpc(meta, opts => fn.__executeServer(opts))`, removes the other exports and exports only the `<name>_createServerFn_handler` functions. Generation uses `sourceMaps: true`, `sourceFileName: id`, and the compiler sets `sourcesContent` to the original code.
Evidence: `S/npm/_tanstack_start-plugin-core/package/src/start-compiler/handleCreateServerFn.ts:10`, `:216-217`, `:328-414`, `:418-421`. `src/start-compiler/compiler.ts:1486-1503`. `src/vite/plugin.ts:248-263`.
Sentry relevance: handler code runs from a module whose id has a query. Unverified: whether the final `sources` entry keeps `?tss-serverfn-split`. A stack frame in a server function can also show the generated name `<var>_createServerFn_handler` and the wrapper `__executeServer`.

**E5. Other route-splitting transforms also put module ids with queries into `sourceFileName`.**
vinxi's tree-shake plugin (`?pick=...` route chunks) calls Babel with `sourceFileName: id`. SolidStart 2's `fs-routes/tree-shake.js` and `lazy.js` return Babel maps. `lazy.js` returns `map: null` when it only appends an export.
Evidence: `S/npm/vinxi_0.5.11/package/lib/plugins/tree-shake.js:38-51`. `S/npm/_solidjs_start_2.2.5/package/dist/config/fs-routes/tree-shake.js:456-494`, `dist/config/lazy.js:65-105`.
Sentry relevance: the query problem in E1 and E4 can also affect route files. Probe 14 must check `sources` in real output.

### F. Where a Vite plugin sees the final server output

**F1. Summary.**
- SolidStart 1: never. The final server bundle is the Nitro v2 rollup build in the parent process (A2, A7). Use a Nitro module from `server.modules` (`rollup:before`, `compiled`).
- SolidStart 2 and TanStack Start with `nitro()`: in the `nitro` Vite environment (D2). A plugin can use `applyToEnvironment` for `nitro` and its `generateBundle` and `writeBundle`. A Nitro module that a Vite plugin registers (the `nitro` property on the Vite plugin) can change Nitro options before the build. The Sentry TanStack SDK uses that (`packages/tanstackstart-react/src/vite/nitroSourceMaps.ts:57-95`).
- SolidStart 2 and TanStack Start without Nitro: the `ssr` environment output (`dist/server`) is final for Vite-based deployment. Third-party deployment plugins can bundle it again (not researched).

Sentry relevance: a shared Sentry helper for Nitro plugin mode covers SolidStart 2 and TanStack Start. SolidStart 1 needs the nitropack 2 path, as today.

## Open questions / for other tickets

- **Query strings in `sources`** (E1, E4, E5). Probe 14 should check the final maps for `?tsr-directive-use-server=`, `?tss-serverfn-split` and `?pick=`.
- **Which `outDir` and `sourcemap` win for the `ssr` service** after Vite merges host and Nitro config (D1). Probe 13.
- **Nitro rc `nitro:service-sourcemap` vs. the Sentry TanStack compose plugin** (D3). Ticket 17.
- **vinxi server minify** (A4). Probe 13 should check if a probe with `build.sourcemap` on still gives original sources after Nitro v2, and whether Nitro v2 reads input maps (A5).
- **Rsbuild.** TanStack Start supports Rsbuild, and Nitro main has `nitro/rsbuild` (C2). The map does not cover it. Candidate for "Not yet specified".
- **TanStack prerender after the Nitro build** (C4). Ticket 16.
- **Third-party deployment plugins** (Netlify, Cloudflare) for SolidStart 2 and TanStack Start bundle the server their own way. Out of the map's preset scope. Note only.
- **SolidStart 2 docs.** `docs.solidjs.com/solid-start/v2/*` pages returned 404 to my fetch. The Nitro requirement claim in B1 rests on `package.json` and the repo fixture, not on the docs.
