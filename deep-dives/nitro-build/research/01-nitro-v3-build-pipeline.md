# 01: How Nitro v3 turns a config into `.output`

Ticket: [01-nitro-v3-build-pipeline](../issues/01-nitro-v3-build-pipeline.md)

## Sources

- Git clone `nitrojs/nitro` at `0008d73` (2026-12-16). Its `package.json` says `3.0.261211-rc`. Below, every `src/` and `docs/` path is in `/Users/sigridh/Documents/DEV/nitro-probes/_sources/git/nitro-v3/`.
- npm `nitro@3.0.261211-rc`, unpacked in `/Users/sigridh/Documents/DEV/nitro-probes/_sources/npm/nitro_3.0.261211-rc/package/`. I spot-checked the published `dist/` against the clone: the `build()` switch (`dist/_build/common.mjs:11056-11089`), the rolldown output options (`dist/_build/rolldown.mjs:42-51`), the `nitro:server-main` plugin (`dist/_build/common.mjs:15275-15282`) and the chunk names (`dist/_build/common.mjs:17549`). They match. Other findings come from the clone only.
- `defu@6.1.7` from the sentry-javascript `node_modules`, for array merge behavior.

## Answer in short

`nitro build` runs four stages: create, prepare, assets and prerender, then bundle. `createNitro` loads the config with c12. A preset is a c12 config layer, below the user config. Config resolvers then fill the options, and one of them picks the builder. `prepare` deletes and creates the output dirs. The selected builder calls `build:before`, builds a bundler config, calls `build:config`, bundles one entry (the preset runtime file, not user code) to `output.serverDir/index.mjs`, writes `nitro.json` and calls `compiled`. Preset post-steps (Vercel, Cloudflare) run in that `compiled` hook. User code gets into the bundle through `#nitro/virtual/*` modules that Nitro renders from the options. The default builder is `rolldown`, or `vite` when `vite.config` contains `nitro(`. Source maps are off by default.

## Stage sequence (CLI mode, `nitro build`)

| # | Step | Code |
|---|------|------|
| 1 | `createNitro()`: `loadOptions` (c12 plus preset layer, then 18 resolvers), then module install, scan and routing sync | `src/nitro.ts:20-85`, `src/config/loader.ts:40-70` |
| 2 | `prepare()`: `rm -rf` and `mkdir` of `output.dir`, `output.publicDir`, `output.serverDir` | `src/build/prepare.ts:10-50` |
| 3 | `copyPublicAssets()` and `prerender()` (not for the `vite` builder, which runs them itself later) | `src/cli/commands/build.ts:56-61` |
| 4 | `build()`: picks the builder module | `src/build/build.ts:22-50` |
| 4a | `build:before` hook | `src/build/rolldown/build.ts:12` |
| 4b | builder config, then the `build:config` hook | `src/build/rolldown/build.ts:13-14` |
| 4c | `scanHandlers`, bundle, `write` to `output.serverDir` | `src/build/rolldown/prod.ts:19-32` |
| 4d | `writeBuildInfo()`: `nitro.json` plus `node_modules/.nitro/last-build.json` | `src/build/rolldown/prod.ts:34`, `src/build/info.ts:60-105` |
| 4e | `compiled` hook (preset post-steps) | `src/build/rolldown/prod.ts:49` |
| 5 | `nitro.close()`: `close` hook (public asset compression) | `src/cli/commands/build.ts:63`, `src/build/build.ts:8-14` |

## Findings

### F1. The CLI build has a fixed order: create, prepare, assets and prerender, bundle, close

`nitro build` calls `createNitro`, `prepare`, `copyPublicAssets`, `prerender`, `build` and `nitro.close()` in this order. With the `vite` builder it skips `copyPublicAssets` and `prerender`, because `buildEnvironments` runs them after the Vite client build.

Evidence: `src/cli/commands/build.ts:41-64`; `src/build/vite/prod.ts:91,102`.

Sentry relevance: prerender runs before the server bundle in CLI mode with rollup or rolldown, so prerendered pages come from a different build than `.output/server` (see F12). An upload step must wait for `compiled` or for the end of the process, not for an earlier stage.

### F2. Builder selection: explicit option, then `vite.config` sniffing, then Bun, then rolldown

`resolveBuilder` runs as the 17th config resolver. It uses `options.builder`, then the `NITRO_BUILDER` env variable (`--builder` on the CLI sets `options.builder`). Valid values: `rolldown`, `rollup`, `rspack`, `vite`, `bun`, and `false` for dev and preview only. With no value, it selects `vite` for a production build when `vite` is installed and a `vite.config.{ts,mts,cts,js,mjs,cjs}` file contains the text `nitro(`. Under `bun --bun` with neither `rolldown` nor `vite` installed, it selects `bun`. Otherwise production builds use `rolldown`. Dev without rolldown and without bundler config falls back to `builder: false`.

Evidence: `src/config/resolvers/builder.ts:10-109`, `hasNitroViteConfig` at `:119-133` (plain `content.includes("nitro(")`); `src/config/loader.ts:40-59`; `docs/3.config/8.build.md:30`.

Sentry relevance: the builder decides which plugin hooks run and how maps are made. A plain text sniff decides it. A `vite.config` that wraps `nitro()` in a helper with another name gets `rolldown`, not `vite`. A Sentry setup that branches on the builder must read `nitro.options.builder` after config resolution. It must not guess from the files.

### F3. Nitro does not pin a bundler; rolldown and rollup come from the user project

Nitro has no direct dependency on `rollup` or `rolldown`. `importRolldown` resolves `rolldown` from the project, then through the project's `vite`, then from Nitro itself, and installs it on demand when it is missing (not in CI). `importRollup` resolves `rollup` from the project. The `vite` builder resolves `vite` from the project root.

Evidence: `src/build/rolldown/_import.ts:15-51`; `src/build/rollup/_import.ts:4-16`; `src/build/vite/build.ts:11-14`; `docs/3.config/8.build.md:30`.

Sentry relevance: two apps on the same Nitro version can bundle with different rolldown versions, so a Sentry plugin cannot rely on one rolldown version for hook support or map output. Read `this.meta.rolldownVersion` at run time.

### F4. All bundling builders share one hook contract: `build:before`, `build:config`, `compiled`

Every builder module calls `build:before`, then makes its config, then calls `build:config` with `{ builder, rollup | rolldown | rspack | bun }`, and calls `compiled` after the output is written. The type docs call `build:config` the "last chance" to change the config. `rollup:before` is deprecated. Nitro calls it from `build:config` for rollup, rolldown and vite. It skips it for rspack and bun.

Evidence: `src/types/hooks.ts:9-19,43-46`; `src/build/rollup/build.ts:7-10`; `src/build/rolldown/build.ts:12-14`; `src/build/rspack/build.ts:14-16`; `src/build/bun/build.ts:9-11`; `src/build/rspack/prod.ts:83`; `src/build/bun/prod.ts:44`; `src/nitro.ts:30,90-117`.

Sentry relevance: a Nitro module that hooks `build:config` reaches the final bundler config for every builder. `compiled` is the earliest point where all server files and maps are on disk. Both are good places for Sentry build logic. Do not use `rollup:before`.

### F5. The Vite builder has a different order: `compiled` runs before `nitro.json`, and after `nitro.close()`

In vite mode, `nitro:prepare` cleans the output in a `buildApp` hook with `order: "pre"`. `build:before` and `build:config` run in the Vite `config` hook (inside `setupNitroContext`), before any environment builds. A `buildApp` hook with `order: "post"` then builds every non-nitro environment with an input (client, ssr and other services). After that it copies public assets, prerenders, calls `vite:compile:before`, builds the `nitro` environment, calls `nitro.close()`, calls `compiled` and only then writes `nitro.json`. In rolldown and rollup mode, `nitro.json` is written before `compiled`, and `close` comes after `compiled`.

Evidence: `src/build/vite/plugin.ts:463-478` (prepare), `:338-344` (buildApp post), `:617-627` (hooks); `src/build/vite/prod.ts:31-54,91-132`; compare `src/build/rolldown/prod.ts:34,49`.

Sentry relevance: a `compiled` hook that reads `nitro.json` (for `serverEntry` or `preset`) works with rolldown but finds no file, or a stale one, with vite. A `close` hook runs before `compiled` with vite. Use `nitro.options` instead of `nitro.json` in hooks.

### F6. `nitro build` with the vite builder runs Vite with an injected plugin and turns off the user's `nitro()`

`viteBuild` sets `globalThis.__nitro_build__`, then calls Vite `createBuilder` with the project root and one plugin, `nitro({ _nitro: nitro })`. While the flag is set, the `nitro()` call in the user's `vite.config` returns `[]`. The CLI-made Nitro instance is used. Inline options from the Vite config go through `applyInlineViteOptions`.

Evidence: `src/build/vite/build.ts:6-29`; `src/build/vite/plugin.ts:51-55,510-558`.

Sentry relevance: `nitro build` and `vite build` on the same app create the Nitro instance in different places, so Nitro modules can see different options. Ticket 02 owns the details.

### F7. Presets are c12 config layers, below the user config

The loader passes `extend: { extendKey: ["extends", "preset"] }` to c12, with a `resolve` function that maps a preset name to a preset object. The preset name comes from the overrides (`--preset`), then `NITRO_PRESET` or `SERVER_PRESET`, then the config files. With no name, `resolvePreset("")` auto-detects from the `std-env` provider, then `defaultPreset`, then the runtime (`deno`, `bun`, else `node`). Matches are filtered by dev or prod and by `compatibilityDate`, and the newest one wins. A preset can `extends` another one (`cloudflare-module` extends `base-worker`). In dev, a preset with a dev variant (for example `vercel-dev`) is used, else `nitro-dev`.

Evidence: `src/config/loader.ts:92-184,196-198`; `src/presets/_resolve.ts:16-118`; `src/presets/cloudflare/preset.ts:123-125`; `src/presets/_nitro/base-worker.ts:3-18`.

Sentry relevance: a preset sets bundler options (`rollupConfig`, `minify`, `inlineDynamicImports`, `node`, `output.*`) like a normal user config would. User config wins over the preset on conflicts. Sentry must read the resolved options and not assume preset defaults.

### F8. Hooks from config layers all run, lowest priority first, then module hooks

`mergeConfig` is `defu` with one change: for `hooks`, it calls hookable `mergeHooks`, so a hook from every layer runs. The code comment says "lowest priority first", so the preset hook runs before the user config hook. `createNitro` adds the merged config hooks (`addHooks`) before it installs modules, so module hooks register after them. Hookable runs handlers serially in registration order.

Evidence: `src/config/_merge.ts:4-21`; `src/nitro.ts:72-76`; preset hooks in `src/presets/vercel/preset.ts:37-50` and `src/presets/cloudflare/preset.ts:148-171`.

Sentry relevance: a Sentry Nitro module's `compiled` hook runs after the preset's `compiled` step. So Vercel's `.vc-config.json` and function dirs, and Cloudflare's wrangler config, exist at that time. Unverified: I did not read hookable's `mergeHooks` code. The order claim rests on the comment and registration order. A probe can confirm it.

### F9. Both rolldown and rollup merge user and preset bundler config over Nitro's defaults with `defu`, so user plugins come first

The rolldown builder computes `defu(rolldownConfig, rollupConfig, nitroDefaults)`. The rollup builder computes `defu(rollupConfig, nitroDefaults)`. The vite builder does the same for the nitro environment. `defu` puts the higher-priority array first (`[...value, ...object[key]]`). So `plugins` from `rolldownConfig` and `rollupConfig` (for example the Cloudflare preset's `cloudflareOutputRewrites`) come before Nitro's own plugins. A scalar such as `output.sourcemap` from user config replaces Nitro's value.

Evidence: `src/build/rolldown/config.ts:83-87`; `src/build/rollup/config.ts:80`; `src/build/vite/bundler.ts:62-86,105-125`; `src/presets/cloudflare/preset.ts:136-143`; `/Users/sigridh/Documents/DEV/sentry-javascript/node_modules/.pnpm/defu@6.1.7/node_modules/defu/dist/defu.mjs:34-35`.

Sentry relevance: a Sentry plugin added through `rollupConfig.plugins` runs before Nitro's `nitro:virtual`, `nitro:externals` and `nitro:sourcemap` plugins for hooks without `order`. A plugin pushed into `config.plugins` in `build:config` runs last. A user `rollupConfig.output.sourcemap: false` silently overrides what Sentry sets on `nitro.options.sourcemap` for the bundler. The `nitro:sourcemap` plugin still gates on `nitro.options.sourcemap` (F14).

### F10. `buildPlugins` is the builder-neutral plugin option, but only `resolveId`, `load` and `transform` are portable

`buildPlugins` (and `nitro.options.buildPlugins.push()` from modules) wraps Nitro's plugin list: `enforce: "pre"` first, then Nitro's plugins, then the rest, then `enforce: "post"`. A hook's own `order` wins. The docs say only `resolveId`, `load` and `transform` work with all builders. Rspack adds `buildStart`, `buildEnd`, `renderChunk`, `generateBundle`, `writeBundle` and `closeBundle`, but chunks have no source map info. With `bun`, "`transform` and `renderChunk` hooks do not update source maps". With `vite`, these plugins apply to the `nitro` environment only.

Evidence: `src/build/plugins.ts:93-99`; `src/types/config.ts:885-899`; `docs/3.config/8.build.md:51,58-94`.

Sentry relevance: debug ID injection with a `renderChunk` hook works with rollup, rolldown and vite only. With `bun` it breaks the maps, and with `rspack` there is no map to update. A Sentry plugin should detect the builder and skip or warn for `bun` and `rspack`.

### F11. The bundle entry is a preset runtime file; user code arrives through `#nitro/virtual/*` modules

`options.entry` comes from the preset (`node-server`: `presets/node/runtime/node-server`; `vercel`: `vercel/runtime/vercel.{format}`, `{format}` replaced in `build:before`; `cloudflare-module`: `cloudflare/runtime/cloudflare-module`). The `nitro:virtual` plugin resolves and loads 18 built-in templates (`#nitro/virtual/app`, `plugins`, `polyfills`, `routing`, `runtime-config`, `server-entry`, `tracing`, and others) plus the user's `virtual` option. It returns `map: null` for each one. `#nitro/virtual/plugins` imports every entry of `options.plugins` in array order. In all three in-scope presets, line 1 of the entry is `import "#nitro/virtual/polyfills"`, which imports each entry of `options.polyfills`.

Evidence: `src/presets/node/preset.ts:4-16`; `src/presets/vercel/preset.ts:19,118-128`; `src/presets/cloudflare/preset.ts:126`; `src/presets/_utils/preset.ts:6-14`; `src/build/virtual/_all.ts:28-56`; `src/build/plugins/virtual.ts:13-66`; `src/build/virtual/plugins.ts:4-19`; `src/build/virtual/polyfills.ts:3-13`; `src/build/env.ts:79,100`; `src/presets/node/runtime/node-server.ts:1`; `src/presets/vercel/runtime/vercel.node.ts:1`; `src/presets/vercel/runtime/vercel.web.ts:1`; `src/presets/cloudflare/runtime/cloudflare-module.ts:1`.

Sentry relevance: Sentry has two build-time ways to run code early, with no file rewriting: `options.plugins` (unshift for first place, as the Vercel preset does for telemetry at `src/presets/vercel/preset.ts:133-138`) and `options.polyfills` (runs before the app is created). Ticket 08 should compare them. Virtual modules show up in maps as `virtual:#nitro/virtual/...` sources with no file on disk (F14).

### F12. Prerender builds a second Nitro instance with the `nitro-prerender` preset into `buildDir`

`prerender()` calls `createNitro` again with the user's `_config` overrides and `preset: "nitro-prerender"`. That preset writes its server to `{{ buildDir }}/prerender` (default `node_modules/.nitro/prerender`) and turns off dependency tracing. Hooks from the config and modules run again on this second instance. The `prerender:config` and `prerender:init` hooks let a module change it. With the vite builder, prerender uses rolldown when it can resolve it, else `builder: false`.

Evidence: `src/prerender/prerender.ts:60-80,457-464`; `src/presets/_nitro/nitro-prerender.ts:3-14`; `src/config/defaults.ts:15`.

Sentry relevance: a Sentry module runs twice per `nitro build` when routes are prerendered. Its `build:config` and `compiled` hooks also fire for the prerender build. Upload logic must check `nitro.options.preset !== "nitro-prerender"`, or it uploads maps of a throwaway bundle. Ticket 16 owns the details.

### F13. Output layout: `index.mjs` entry, `_`-prefixed chunk folders, `nitro.json` at the output root

Defaults: `output.dir = {{ rootDir }}/.output`, `serverDir = {{ output.dir }}/server`, `publicDir = {{ output.dir }}/public`. Rollup, rolldown and vite builders write ESM with `entryFileNames: "index.mjs"` and a shared `getChunkName`:

- `_runtime.mjs`: rolldown runtime (and rollup's commonjs helpers).
- `_libs/<pkg>[+<pkg>].mjs`: `node_modules` code. Names longer than 30 chars become `<group>+[...].mjs`.
- `_routes/<route path>.mjs`: chunks whose last module is a route handler.
- `_tasks/[name].mjs`, `_virtual/[name].mjs`, `_raw/[name].mjs`, `_wasm/[name].mjs`, `_build/[name].mjs` (code from `buildDir`), `_ssr/[name].mjs` (vite services output), `_chunks/[name].mjs` (the rest).

No chunk name has a content hash. Bun names chunks `_chunks/[name]-[hash].mjs`. `nitro.json` holds `date`, `preset`, `envName`, `framework`, `versions.nitro`, `serverEntry` (relative path), `publicDir`, `commands` and some preset config keys (`vercel`, `cloudflare`, and others). It holds no file list and no source map setting.

Per preset:

- `node-server`: `.output/server/index.mjs` plus chunks, traced `node_modules/` and `package.json` written by `nf3` into `serverDir` (externals plugin, `buildEnd`); `.output/public/`; `.output/nitro.json`.
- `vercel`: `output.dir = .vercel/output`, `serverDir = .vercel/output/functions/__server.func`, `publicDir = .vercel/output/static/<baseURL>`. `compiled` writes `config.json`, `.vc-config.json` (with `shouldAddSourcemapSupport: true` when `sourcemap` is on) and extra function dirs. `nitro.json` is at `.vercel/output/nitro.json`.
- `cloudflare-module`: `.output/server/index.mjs` with ESM and code splitting (it overrides `base-worker`'s `iife` and `inlineDynamicImports`). `node: false` and `noExternals: true` from `base-worker`, so Nitro bundles all dependencies and traces none. `minify: false`. `compiled` writes the wrangler config, the headers and redirects files, `.output/package.json` (`main: ./server/index.mjs`) and `.output/package-lock.json`. Public files go to `.output/public/<baseURL>`.

Evidence: `src/config/defaults.ts:13-20,79`; `src/config/resolvers/paths.ts:42-56`; `src/build/rolldown/config.ts:62-80`; `src/build/rollup/config.ts:64-77`; `src/build/vite/bundler.ts:47-54`; `src/build/chunks.ts:13-153`; `src/build/info.ts:60-105`; `src/presets/_types.gen.ts:25`; `src/types/nitro.ts:152-174`; `src/build/plugins/externals.ts:201-240`; `src/build/plugins.ts:60-78`; `src/presets/vercel/preset.ts:28-32,46-49`; `src/presets/vercel/build-output.ts:24-50`; `src/presets/cloudflare/preset.ts:123-171`; `src/presets/_nitro/base-worker.ts:3-18`; `docs/3.config/8.build.md:51`.

Sentry relevance: the server output is `output.serverDir`, not always `.output/server` (Vercel: `.vercel/output/functions/__server.func`). Sentry must read it from `nitro.options.output`. File names have no hashes, so the same name holds different code across builds. Matching must use debug IDs, not file names. Traced `node_modules/` under `serverDir` hold third-party files that a glob such as `serverDir/**/*.mjs` would pick up for upload.

### F14. Source maps are off by default; a Nitro plugin then strips `sourcesContent` and rewrites virtual sources

`sourcemap` defaults to `false`. When it is on (and not in dev), `baseBuildPlugins` adds `nitro:sourcemap`. Its `generateBundle` hook changes virtual sources to `virtual:<id>`. With `experimental.sourcemapMinify` not set to `false` (the default), it also deletes `sourcesContent` and `x_google_ignoreList`, and clears `mappings` of maps whose sources are all in `node_modules`. The bundlers already get `sourcemapExcludeSources: true` for this case. Rollup always gets it. `sourcemapIgnoreList` marks `node_modules` paths. Rolldown minifies with `"dce-only"` when `minify` is off.

Evidence: `src/config/defaults.ts:79`; `src/build/plugins.ts:80-88`; `src/build/plugins/sourcemap.ts:11-90`; `src/build/rolldown/config.ts:73-79`; `src/build/rollup/config.ts:73-75`; `docs/3.config/2.features.md:87-89`.

Sentry relevance: the Sentry SDK must turn on `nitro.options.sourcemap` itself. The maps it then gets have no `sourcesContent`, so Sentry needs the original files at upload time or must set `experimental.sourcemapMinify: false`. Ticket 04 owns the details.

## Open questions / for other tickets

- **04 (source map output):** `nitro:server-main` prepends `globalThis.__nitro_main__ = import.meta.url; ` to line 1 of every entry chunk in `renderChunk` and returns `map: null` (`src/build/plugins/server-main.ts:4-15`). Unverified: whether rollup and rolldown treat that as "no map change". If they do, line 1 columns of `index.mjs` shift by about 45 characters in the map. That matters for minified, single-line output.
- **04:** with the vite builder, `nitro.options.sourcemap` goes to the nitro environment's `build.sourcemap` (`src/build/vite/env.ts:28`). It is unverified whether a `rolldownConfig.output.sourcemap` from a user or `build:config` overrides Vite's value there.
- **02 / 03:** Vite plugins with a `.nitro` property register as Nitro modules (`src/build/vite/plugin.ts:526-529`). A Sentry Vite plugin can carry its Nitro module this way. With `nitro build` and the vite builder, it is unclear whether those modules reach the CLI-made instance (F6).
- **03 (double bundling):** Vite service environments (for example `ssr`) build to `{{ buildDir }}/vite/services/<name>` with their own `build.sourcemap`, then the nitro environment bundles them again into `_ssr/` chunks. The `nitro:service-sourcemap` plugin takes part (`src/build/vite/bundler.ts:35-37`, `src/build/vite/env.ts:96-97`).
- **05:** `nf3` traces externals in `buildEnd` with `order: "post"` and writes into `serverDir`. With `node: false` (cloudflare), Nitro adds no externals plugin.
- **06:** Vercel `generateFunctionFiles` links or copies `__server.func` into ISR and route function dirs. It is unknown whether `.map` files go with them.
- **08:** compare `options.plugins` (unshift) and `options.polyfills` as init points (F11).
- **16:** a Sentry module runs twice (F12).
- **New:** no chunk file name has a hash (F13). This is relevant to the map's "build determinism and release names" item.
