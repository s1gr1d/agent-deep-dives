# 07: Where can a build tool inject debug IDs and upload source maps in each mode?

Ticket: [../issues/07-debug-id-and-upload-points.md](../issues/07-debug-id-and-upload-points.md)

## Answer

- Inject debug IDs inside the bundler run that writes `.output/server`. Nitro writes no server JS after that run. But the `vercel` preset copies the server dir in its `compiled` hook, so a later injection misses the copies.
- Upload after the preset `compiled` hooks. A Nitro module `compiled` hook is the latest hook with final server files in every mode. A Vite `buildApp` hook with `order: "post"` that comes after `nitro()` is later still in plugin mode.
- Do not use Nitro `close` as "build is done" in plugin mode. There `close` runs before `compiled`.
- Do not use `closeBundle` on Nitro's own rollup/rolldown config. In CLI mode Nitro never calls `bundle.close()`, so that hook never runs.
- Native debug IDs (`output.sourcemapDebugIds`) go through Nitro. Nitro does not set, block or override the option, and Nitro's map plugin keeps the `debugId` field.

Sources: Nitro v3 clone `nitrojs/nitro` at `0008d73a` (package.json says `3.0.261211-rc`, same as the npm tarball). Nitro v2 clone `nitrojs/nitro-v2` at `ba32ed77` (`2.14.0`). Vite 8.4.4 and rolldown 1.5.1 (the `~1.5.0` dependency of Vite 8.4.4) from npm. I read code only. I did not run a build. Probe tickets 12 to 14 must confirm the runtime order.

Path prefixes used below:

- `V3` = `~/Documents/DEV/nitro-probes/_sources/git/nitro-v3`
- `V2` = `~/Documents/DEV/nitro-probes/_sources/git/nitro-v2`
- `NPM` = `~/Documents/DEV/nitro-probes/_sources/npm`

## Hook order per mode

### CLI mode, v3, `rolldown` or `rollup` builder (`nitro build`)

1. `prepare` cleans the output dir. Then `copyPublicAssets` and `prerender` run. (`V3/src/cli/commands/build.ts:56-60`)
2. `build:before`. (`V3/src/build/rolldown/build.ts:12`, `V3/src/build/rollup/build.ts:7`)
3. `build:config` gets `{ builder, rolldown }` or `{ builder, rollup }`. It is the last chance to change the bundler config. The deprecated `rollup:before` runs from inside `build:config`. (`V3/src/build/rolldown/build.ts:14`, `V3/src/nitro.ts:30`, `V3/src/nitro.ts:88-117`, `V3/src/types/hooks.ts:10-17,43-44`)
4. The bundler runs. `buildEnd` comes first. Nitro's externals plugin traces `node_modules` into the server dir in `buildEnd`. Then `renderChunk`, `generateBundle`, the file write and `writeBundle` run. (`V3/src/build/plugins/externals.ts:201-232`, `V3/src/build/rolldown/prod.ts:30-31`)
5. `writeBuildInfo` writes `.output/nitro.json`. (`V3/src/build/rolldown/prod.ts:34`, `V3/src/build/info.ts:60-105`)
6. `compiled`. Preset hooks run here. (`V3/src/build/rolldown/prod.ts:49`, `V3/src/build/rollup/prod.ts:50`)
7. `close` runs from `nitro.close()` in the CLI. A `hookOnce("close")` compresses the public dir only. (`V3/src/cli/commands/build.ts:63`, `V3/src/build/build.ts:8-14`)

Nitro picks the `vite` builder for `nitro build` when Vite is installed and a `vite.config` has the `nitro()` plugin. Without that, it picks `rolldown`. (`V3/src/config/resolvers/builder.ts:55-63`) With the `vite` builder, `nitro build` runs the plugin-mode order below inside `createBuilder().buildApp()`. (`V3/src/build/vite/build.ts:20-28`)

### Plugin mode, v3 (`nitro()` in `vite.config`, `vite build`)

1. Vite `config` hook of `nitro:init` creates Nitro. It calls `build:before`, then resolves the bundler config, then calls `build:config` with `builder: "vite"`. This happens during config resolution, before any environment builds. (`V3/src/build/vite/plugin.ts:79-86`, `V3/src/build/vite/plugin.ts:616-628`)
2. Vite `builder.buildApp()` calls the `buildApp` hooks one after the other. The order is `pre`, normal, `post`. Inside one group the plugin array order applies. The user `builder.buildApp` config function runs just before the first `post` hook. (`NPM/vite_8.4.4/package/dist/node/chunks/node.js:36027-36042`)
3. `nitro:prepare` `buildApp` (`order: "pre"`) cleans the output dir. (`V3/src/build/vite/plugin.ts:459-472`)
4. `nitro:main` `buildApp` (`order: "post"`) runs `buildEnvironments`. (`V3/src/build/vite/plugin.ts:338-344`) Its steps:
   1. It builds each other environment (client, SSR service and so on). (`V3/src/build/vite/prod.ts:31-54`)
   2. It copies public assets and prerenders. Then it calls `vite:compile:before`. (`V3/src/build/vite/prod.ts:91-105`)
   3. It builds the `nitro` environment. Vite runs `write` (with `generateBundle` and `writeBundle`) and then `bundle.close()` (with `closeBundle`) for each environment. (`V3/src/build/vite/prod.ts:118`, `NPM/vite_8.4.4/package/dist/node/chunks/node.js:35605,35618`)
   4. It calls `nitro.close()`. **`close` runs here, before `compiled`.** (`V3/src/build/vite/prod.ts:122`)
   5. It calls `compiled`. Preset hooks run here. (`V3/src/build/vite/prod.ts:125`)
   6. It compresses public assets and writes `nitro.json`. (`V3/src/build/vite/prod.ts:127-132`)
5. Any `buildApp` hook that is `post` and comes after `nitro()` in the plugin array runs after step 4.6.

`nitro.close()` keeps its promise, so a second `nitro.close()` from the CLI does not run `close` hooks again. (`V3/src/nitro.ts:46`)

### Embedded mode

- **Nuxt 4.7.1 (nitropack 2).** Order: Nuxt `build:done`, then `nitro:build:before`, `prepare`, `prerender`, `build(nitro)` with v2 order (below). `close` runs later, when Nuxt closes. (`NPM/_nuxt_nitro-server_4.7.1/package/dist/index.mjs:2354-2374`, `:2169`) Nuxt copies public assets in `rollup:before`. (`:2306-2309`)
- **Nuxt 5.0.0-alpha.0 (nitro 3).** Two paths. (`NPM/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:40-42`)
  - Default path: Nuxt adds the `nitro()` Vite plugins to its own Vite build, so it is plugin mode. (`:568-610`) Nuxt also forwards its own `close` to `nitro.hooks.callHook("close")`. That call does not go through the kept promise of `nitro.close()`. (`:3483`) So `close` hooks probably run twice: once before `compiled` and once when Nuxt closes. Unverified at runtime.
  - Path where the server builds separately (`setupLegacyDevAndBuild`): `build:done`, `prepare`, `prerender`, `build(nitro)` with v3 CLI order. (`:1138-1160`)
- **vinxi 0.5.11 (SolidStart 1).** `build(nitro)` then `nitro.close()`, both nitropack 2. (`NPM/vinxi_0.5.11/package/lib/build.js:394-396`)
- SolidStart 2.2.5 imports `nitro/vite` (`NPM/_solidjs_start_2.2.5/package/dist/config/index.js`). It is plugin mode. Ticket 11 owns the details.

### v2 deltas (nitropack 2.14.0)

- Order: `build:before`, `rollup:before`, `rollup()` and `write`, `nitro.json`, `compiled`, then `close` from the CLI. (`V2/src/core/build/build.ts:7-9`, `V2/src/core/build/prod.ts:30-82`, `V2/src/cli/commands/build.ts:55-59`)
- v2 has no `build:config` and no `vite:compile:before`. `rollup:before` is the config hook.

## Findings

### F1. Nitro never closes its own rollup or rolldown bundle in CLI mode

Claim: `buildProduction` calls `rolldown.rolldown(config)` and `build.write(...)`. It never calls `build.close()`. The rollup builder does the same. Rolldown runs `closeBundle` only from `bundle.close()`. So a plugin in `rolldownConfig.plugins` or `rollupConfig.plugins` never gets `closeBundle` in a production CLI build. `writeBundle` does run.
Evidence: `V3/src/build/rolldown/prod.ts:30-31`, `V3/src/build/rollup/prod.ts:27-32`. The published dist is the same: `NPM/nitro_3.0.261211-rc/package/dist/_build/rolldown.mjs:133`, `NPM/nitro_3.0.261211-rc/package/dist/_build/rollup.mjs:170`. Rolldown docs: `NPM/rolldown_1.5.1/package/dist/shared/define-config-B7OhCYvl.d.mts:3536-3560`. v2 is the same: `V2/src/core/build/prod.ts:30-38`.
Sentry relevance: a Sentry rollup plugin added through Nitro's bundler config must inject and upload in `writeBundle` or earlier. Upload or cleanup work in `closeBundle` is lost in CLI mode, but it runs in plugin mode, where Vite closes each environment bundle.

### F2. In plugin mode `close` runs before `compiled`

Claim: `buildEnvironments` calls `nitro.close()` right after the `nitro` environment build and before `compiled`. In CLI mode the order is the other way round.
Evidence: `V3/src/build/vite/prod.ts:118-125`. CLI: `V3/src/build/rolldown/prod.ts:49`, then `V3/src/cli/commands/build.ts:63`.
Sentry relevance: a Nitro module that uploads in `close` runs before preset output in plugin mode. Use `compiled` in all modes instead.

### F3. `compiled` order: preset first, then user config, then modules

Claim: Nitro merges config hooks with the lowest-priority source first, so preset hooks come before user config hooks. `createNitro` registers config hooks with `addHooks`, then installs modules. Module hooks therefore come after preset and config hooks. `callHook` runs handlers one after the other and waits for each.
Evidence: `V3/src/config/_merge.ts:4-21` (the "lowest priority first" rule comes from the doc comment; I did not trace c12 layer order). `V3/src/nitro.ts:73-76`. Serial calls: `NPM/nitro_3.0.261211-rc/package/dist/_libs/hookable.mjs` (`callHook` uses the serial caller `a`).
Sentry relevance: a `compiled` hook in a Nitro module sees the output after the preset changed it. This includes the Vercel function copies. Probe ticket 12 must confirm the order for presets that a host framework adds.

### F4. Nitro writes no server JS after the bundler write, but the Vercel preset copies it

Claim: after the bundle write, Nitro core writes only `nitro.json`, `node_modules/.nitro/last-build.json` and compressed public files. In `compiled`, the `vercel` preset writes `config.json` and `.vc-config.json`. For ISR routes with `functionRules`, for `functionRules` routes, for the scheduled-tasks function and for observability routes, it copies the whole server dir into another `.func` dir with `fsp.cp`. Other ISR routes get a symlink. `cloudflare-module` writes `wrangler` config, `package.json` and `package-lock.json` in `compiled`. It does not touch server JS. Its code rewrite plugin runs in `renderChunk` (`order: "post"`), inside the bundler run.
Evidence: `V3/src/build/info.ts:60-105`. `V3/src/presets/vercel/preset.ts:46-49`, `V3/src/presets/vercel/build-output.ts:21-50,70-80,91-140`, `V3/src/presets/vercel/functions.ts:35-78`. `V3/src/presets/cloudflare/preset.ts:148-176`, `V3/src/presets/cloudflare/output-plugins.ts:25-31`.
Sentry relevance: inject debug IDs and delete maps in the bundler run (`writeBundle` or earlier). Then the Vercel copies get the same debug IDs and no stray maps. If maps are deleted after `compiled`, the copied `.func` dirs keep their maps and ship them. Ticket 06 owns the full preset list.

### F5. The latest point with final server files

Claim: the server files are final after the preset `compiled` hooks finish. In order of time, the safe upload points are:

| Mode | Latest safe point | Also safe (same files, before the Vercel copies) |
| --- | --- | --- |
| CLI v3 (rolldown, rollup) | Nitro module `compiled` hook | `writeBundle` of a plugin in Nitro's bundler config |
| CLI v3 with `vite` builder, plugin mode | Vite `buildApp` with `order: "post"` after `nitro()` in the plugin array | Nitro module `compiled`; `writeBundle` or `closeBundle` of the `nitro` environment |
| Nuxt 4 (v2 embedded) | Nitro `compiled`, or Nitro `close` (runs at Nuxt close) | `writeBundle` in Nitro `rollupConfig` |
| Nuxt 5 default (plugin mode) | Nitro `compiled` | same as plugin mode |
| v2 CLI | Nitro `close` | `compiled`, `writeBundle` |

Evidence: F1 to F4 and the order lists above.
Sentry relevance: one Nitro module with a `compiled` hook covers all modes for upload. Plugin mode also lets a Vite plugin do it, but only if it is applied to the `nitro` environment. The `ssr` service environment output is not final, because Nitro bundles it again (see F8).

### F6. `output.sourcemapDebugIds` passes through Nitro

Claim: Nitro does not set `sourcemapDebugIds` anywhere. It merges the user `rolldownConfig` and `rollupConfig` over its defaults with `defu`, so a user `output.sourcemapDebugIds: true` reaches the bundler. In plugin mode the same merge feeds `build.rolldownOptions` of the `nitro` environment. Vite 8 spreads the user `rolldownOptions.output` into its own output options, so the key survives there too. Rolldown 1.5.1 has the option. Rollup has it from 4.25.0. nitropack 2.14.0 needs `rollup ^4.68.8`.
Evidence: `grep -rni debugid V3/src` finds nothing. `V3/src/build/rolldown/config.ts:83-87`, `V3/src/build/rollup/config.ts:79`, `V3/src/build/vite/bundler.ts:62-86`, `V3/src/build/vite/env.ts:21-29`. Vite: `NPM/vite_8.4.4/package/dist/node/chunks/node.js:35515-35553` (`...output` at 35538). Rolldown: `NPM/rolldown_1.5.1/package/dist/shared/define-config-B7OhCYvl.d.mts:494-501`. Rollup 4.24.4 has no `sourcemapDebugIds` in `dist/rollup.d.ts`, 4.25.0 has it (checked with `npm pack` in a scratch dir). `NPM/nitropack_2.14.0/package/package.json` (`rollup: ^4.68.8`).
Sentry relevance: native debug IDs work with Nitro without a patch. Users set them through `rolldownConfig` (CLI) or the same option (plugin mode, through Nitro).

### F7. Nitro and Vite keep the `debugId` field when they rewrite maps

Claim: `nitro:sourcemap` (`generateBundle`) parses each `.map` asset. It deletes only `sourcesContent` and `x_google_ignoreList`. It empties `mappings` when all sources are in `node_modules`. It then writes the whole object back, so `debugId` stays. v2 `nitro:sourcemap-minify` does the same. Vite 8 copies `debugId` to the new map when its preload rewrite changes a chunk.
Evidence: `V3/src/build/plugins/sourcemap.ts:24-74`, `V2/src/rollup/plugins/sourcemap-min.ts:6-28`, `NPM/vite_8.4.4/package/dist/node/chunks/node.js:28862-28868`.
Sentry relevance: native debug IDs survive Nitro's map clean-up. A map with empty `mappings` keeps its `debugId`, but it resolves no frames. Unverified: whether rolldown puts the `//# debugId=` comment in the JS when `minify` drops comments. Vite sets `comments.legal` and `comments.jsdoc` to `!minify` (`NPM/vite_8.4.4/package/dist/node/chunks/node.js:35543-35548`).

### F8. Native debug IDs are not a runtime registry

Claim: rolldown documents `sourcemapDebugIds` as "emitted in source and sourcemaps". That is the `//# debugId=` comment and the map field. The Sentry SDK finds debug IDs at runtime through the `_sentryDebugIds` or `_debugIds` globals.
Evidence: `NPM/rolldown_1.5.1/package/dist/shared/define-config-B7OhCYvl.d.mts:494-501`. SDK: `packages/core/src/utils/debug-ids.ts:27-31` in this repo.
Sentry relevance: native debug IDs alone do not fill `debug_meta` in server events. A Sentry plugin still needs its runtime snippet, or the SDK must read the IDs another way. Unverified: whether rolldown emits any runtime registration. Ticket 14 can check the output.

### F9. Traced `node_modules` land in the server dir before `writeBundle`

Claim: the externals plugin traces and writes `node_modules` into `output.serverDir` in `buildEnd` (`order: "post"`). This is before chunk rendering and `writeBundle`.
Evidence: `V3/src/build/plugins/externals.ts:201-232` (`outDir: nitro.options.output.serverDir` at `V3/src/build/plugins.ts:72-75`).
Sentry relevance: a glob over `.output/server/**` at any upload point includes traced third-party files. Those files carry no bundler debug IDs. Ticket 05 owns the content.

## Open questions / for other tickets

- **Double bundling of the SSR service (plugin mode, Nuxt 5, SolidStart 2, TanStack Start).** A Vite plugin's `writeBundle` also runs for the `ssr` environment, whose output in `buildDir/vite/services/ssr` Nitro bundles again. `nitro:service-sourcemap` loads its `.map` so the final maps chain (`V3/src/build/plugins/service-sourcemap.ts:8-25`). Open question for tickets 04 and 14: what happens to a debug ID snippet and `//# debugId=` comment that the first build injected?
- **Nuxt 5 `close` runs twice** (see Embedded mode). Probe ticket 13 should count `close` calls.
- **Nuxt 5 `ParallelBuildPlugin`** also has `buildApp` `order: "post"` (`NPM/_nuxt_vite-builder_5.0.0-alpha.0/package/dist/vite-DxqNZlVy.mjs:2030-2041`). Its order relative to `nitro:main` decides what a later `post` plugin sees. Ticket 10.
- **Vercel copies with `excludeFiles`.** `createFunctionDirWithCustomConfig` runs an excluder on each copy. Can users exclude `.map` files there? Ticket 06.
- **Other builders.** The `rspack` and `bun` builders have their own `writeBundle` and `closeBundle` emulation (`V3/src/build/rspack/_host.ts:71-86`, `V3/src/build/bun/_output.ts:95`). Out of scope (not default), but `rollup:before` is skipped for them (`V3/src/nitro.ts:95-102`).
