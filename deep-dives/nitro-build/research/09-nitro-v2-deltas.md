# Nitro v2 build-side deltas (nitropack 2.14.0 vs nitro 3.0.261211-rc)

Ticket: [09](../issues/09-nitro-v2-deltas.md).

## Answer

nitropack 2.14.0 is a rollup-only build with one hook into the bundler config (`rollup:before`). It has no Vite plugin mode. Its config key is `sourceMap` (camelCase), it is on by default, and it accepts `"hidden"`. By default it keeps npm dependencies external on Node presets and copies them into `.output/server/node_modules` with `@vercel/nft`. v3 differs on all of these points. Its key is `sourcemap` (off by default), it has a builder choice (rolldown is the default), a `build:config` hook and `buildPlugins`, and it bundles dependencies by default.

The two Nitro majors are both in scope. Nuxt 4.7.1 (`@nuxt/nitro-server` depends on `nitropack ^2.14.0`) and SolidStart 1.x (through vinxi 0.5.11, `nitropack ^2.11.10`) run on v2. Nuxt 5 alpha runs on v3.

Sources: the `nitrojs/nitro-v2` clone is at tag `v2.14.0` (commit `ba32ed7`). I checked the important code paths against the published `dist/` in `_sources/npm/nitropack_2.14.0`, and they match. Paths below use these prefixes:

- `V2` = `/Users/sigridh/Documents/DEV/nitro-probes/_sources/git/nitro-v2`
- `V3` = `/Users/sigridh/Documents/DEV/nitro-probes/_sources/git/nitro-v3`
- `NPM` = `/Users/sigridh/Documents/DEV/nitro-probes/_sources/npm`

## Delta table

| Area | nitropack 2.14.0 | nitro 3.0.261211-rc |
|---|---|---|
| Builder | rollup 4 only | `rolldown` (default), `rollup`, `vite`, `rspack`, `bun`, `false` |
| TS transform | esbuild, target `es2019` | oxc, target `esnext` |
| Config hook | `rollup:before(nitro, config)` | `build:config(nitro, { builder, rollup \| rolldown \| ... })`; `rollup:before` deprecated |
| Builder-neutral plugins | none | `buildPlugins` with `enforce` |
| Vite plugin mode | none | `nitro/vite` |
| Map option | `sourceMap: boolean \| "inline" \| "hidden"`, default `true` | `sourcemap: boolean`, default `false` |
| Map post-processing | `nitro:sourcemap-minify`: blank `mappings` if all sources are in `node_modules` | `nitro:sourcemap`: same, plus deletes `sourcesContent` and `x_google_ignoreList`, plus `virtual:` names |
| Dependencies (Node presets) | external, traced with `@vercel/nft` into `server/node_modules` | bundled into `_libs/*` chunks, except a built-in list and `traceDeps` |
| Chunk names | `chunks/{build,app,nitro,routes,tasks,_}/` | `_libs/`, `_chunks/`, `_routes/`, `_ssr/`, `_build/`, ... |
| `cloudflare-module` minify | `true` (from `base-worker`) | `false` |
| Vercel function dir | `functions/__fallback.func` | `functions/__server.func` |
| Dev runtime | rollup watch to `.nitro/dev/index.mjs`, run in a `worker_threads` Worker | env-runner; can run with no builder (`builder: false`) |

## Findings

### 1. Builder: rollup only, one code path

v2 has one build function. It calls `build:before`, makes the rollup config, calls `rollup:before` with the same object, then runs `rollup.rollup()` + `build.write()` or `rollup.watch()`. There is no builder option. `rolldown` is only a dev dependency, for plugin types: `RollupConfig.plugins` accepts Rollup and Rolldown plugin objects so that Vite 8 plugins type-check.

v3 picks one of six builders in `build()`, and defaults to `rolldown` for production builds.

- Evidence: `V2/src/core/build/build.ts:6-13`; `V2/src/core/build/prod.ts:30-37`; `V2/src/core/build/dev.ts:54-61`; `V2/package.json:149` (`rollup ^4.68.8` in dependencies), `V2/package.json:201` (`rolldown` in devDependencies); `V2/src/types/rollup.ts:10-18`. v3: `V3/src/build/build.ts:22-50`, `V3/src/config/resolvers/builder.ts:89-98`.
- Sentry relevance: on v2, a Rollup plugin is the only bundler integration point, and it always runs on real rollup 4. One Rollup-plugin implementation (for example `@sentry/rollup-plugin`) covers every v2 build. v3 needs Rolldown, Vite and maybe other bundler variants.

### 2. Hooks: `rollup:before` is the config hook; there is no `build:config`, `buildPlugins` or `vite:compile:before`

The v2 `NitroHooks` interface has `build:before`, `rollup:before`, `compiled`, `rollup:reload`, the dev hooks and the prerender hooks. It has nothing more. `rollup:before` receives the live config object that `rollup.rollup()` gets next. Plugins pushed there run after all Nitro plugins (terser and `nitro:sourcemap-minify` included).

v3 adds `build:config` and `vite:compile:before`, and keeps `rollup:before` as a deprecated shim. The shim runs only for the `rollup` and `rolldown` builders, logs a deprecation warning, and is skipped (with a warning) for `rspack` and `bun`.

- Evidence: `V2/src/types/hooks.ts:8-29`; `V2/src/core/build/build.ts:8-9`. v3: `V3/src/types/hooks.ts:17-18, 43-46`; `V3/src/nitro.ts:90-116`.
- Sentry relevance: an SDK that supports both majors must hook `rollup:before` on v2 and `build:config` on v3. If it uses `rollup:before` on v3, users see a deprecation warning, and the hook does nothing on `rspack` and `bun`.

### 3. User `rollupConfig.plugins` run before Nitro's own plugins

v2 merges `nitro.options.rollupConfig` into the default config with `defu`, user value first. The default `plugins` array is empty at merge time. Nitro then pushes its own plugins (unimport, replace, esbuild, externals, node-resolve, commonjs, terser, sourcemap-minify) after the merge. So a plugin in `rollupConfig.plugins` comes first in the array. It sees TypeScript before esbuild transforms it, and it runs before the externals plugin resolves IDs.

v3 also puts `rollupConfig` plugins first (`defu` after the plugins are built), but v3 has `buildPlugins` with `enforce: "pre" | "post"` for explicit order.

- Evidence: `V2/src/rollup/config.ts:124-156` (merge, `plugins: []`), then pushes at `:191-577`. v3: `V3/src/build/rollup/config.ts:23, 80`; `V3/src/build/plugins.ts:94-99`.
- Sentry relevance: on v2 there is no "post" slot through config. A plugin that must see final chunks (debug ID injection, map upload) must use output-phase hooks (`renderChunk`, `generateBundle`, `writeBundle`). Those hooks run after the transforms no matter where the plugin is in the array. A plugin that must see transformed JS in `transform` must be pushed in `rollup:before` instead. The SDK already pushes into `nitro.options.rollupConfig.plugins` (`packages/nuxt/src/vite/addServerConfig.ts:226-233`).

### 4. Source map option: `sourceMap` (camelCase), default `true`, accepts `"hidden"`

The v2 option is `sourceMap: boolean | "inline" | "hidden"`. The default is `true`. The value goes as-is to `output.sourcemap` and to esbuild (`"hidden"` becomes esbuild `"external"`). `output.sourcemapExcludeSources` is `true`, so maps have no `sourcesContent`. `sourcemapIgnoreList` marks `node_modules` sources. A user `rollupConfig.output.sourcemap` wins over `sourceMap`, because `defu` puts the user value first.

v3 renamed the option to `sourcemap`, typed it `boolean`, and set the default to `false`. v3 has no alias for the old `sourceMap` key: a grep of `V3/src/config` finds none.

- Evidence: `V2/src/types/config.ts:235`; `V2/src/core/config/defaults.ts:86` (also `NPM/nitropack_2.14.0/package/dist/core/index.mjs:124`); `V2/src/rollup/config.ts:149-153`; `V2/src/rollup/plugins/esbuild.ts:65`. v3: `V3/src/types/config.ts:1017`, `V3/src/config/defaults.ts:79`. Nuxt 4.7.1 sets the v2 key from `nuxt.options.sourcemap.server`: `NPM/_nuxt_nitro-server_4.7.1/package/dist/index.mjs:1805`.
- Sentry relevance: on v2, server maps exist by default, so the SDK only has to make them hidden or delete them after upload. On v3 the SDK must turn them on. An SDK that writes `nitroConfig.sourceMap = 'hidden'` (as `packages/nuxt/src/vite/sourceMapDeletion.ts:46-50` does) changes nothing on v3, because v3 reads `sourcemap`. v3 also has no `"hidden"` in its type. Whether v3 passes `"hidden"` through to the bundler is unverified.

### 5. Map post-processing: v2 blanks library-only maps and does less than v3

The v2 `nitro:sourcemap-minify` plugin runs in `generateBundle` when `sourceMap` is on, the build is not dev, and `experimental.sourcemapMinify !== false`. It only sets `mappings = ""` when every entry in `sources` contains `node_modules`. It does not delete `sourcesContent` (rollup already leaves it out) or `x_google_ignoreList`, and it does not rename virtual-module sources.

v3 `nitro:sourcemap` does the same blanking. It also deletes `sourcesContent` and `x_google_ignoreList`, and rewrites virtual-module sources to `virtual:<id>`.

- Evidence: `V2/src/rollup/plugins/sourcemap-min.ts:6-28` (same code in `NPM/nitropack_2.14.0/package/dist/rollup/index.mjs:1608-1622`); registration `V2/src/rollup/config.ts:556-563`; option `V2/src/types/config.ts:137`. v3: `V3/src/build/plugins/sourcemap.ts:19-77`, `V3/src/build/plugins.ts:81-88`.
- Sentry relevance: in both majors, a chunk built only from `node_modules` code ships a map with empty `mappings`. Frames in that chunk do not resolve. On v2 this matters less for Node presets, because most dependencies are external (finding 6). On v2, virtual-module sources keep the bundler's raw ID. The exact form is unverified and needs a probe. An upload tool could see them as missing files.

### 6. Externals: v2 keeps npm dependencies external and copies them with `@vercel/nft`

On Node presets (`node-server`, `vercel`), v2 makes every module under `nodeModulesDirs` external. Exceptions are an inline list: aliases, the runtime directory, `srcDir`, handlers, and `runtimeDependencies` (h3, ufo, unstorage, ... 23 packages). In `buildEnd`, the plugin traces the external files with `@vercel/nft`. It copies them into `<serverDir>/node_modules` and writes `<serverDir>/package.json`. Worker presets (`base-worker`, which `cloudflare-module` extends) set `noExternals: true` and bundle everything. `experimental.legacyExternals` selects an older plugin.

v3 does the opposite. Its externals plugin is a no-op unless a dependency matches `traceDeps` or a built-in list from `nf3/db`. So by default v3 bundles dependencies into `_libs/<pkg>` chunks.

- Evidence: `V2/src/rollup/config.ts:413-505`; `V2/runtime-meta.mjs:9-33`; `V2/src/rollup/plugins/externals.ts:166-172, 245-262, 367, 510`; `V2/src/presets/_nitro/base-worker.ts:6-8`; `V2/src/types/config.ts:114`. v3: `V3/src/build/plugins.ts:59-75`; `V3/src/build/plugins/externals.ts:28-32, 81-85, 302-310`; `NPM/nf3_0.4.4/package/dist/db.mjs:1`; `V3/src/build/chunks.ts:17, 85`.
- Sentry relevance: on v2 Node presets, `@sentry/*` and OpenTelemetry stay as files in `server/node_modules`. They are not in the bundle and not in the bundle's maps. The SDK's import-in-the-middle and require-in-the-middle hooks see real package paths. On v2 `cloudflare-module`, everything is bundled. An SDK that wants to force a package external or traced must use `externals.inline/external/traceInclude` on v2, and `traceDeps` on v3.

### 7. Presets in scope: same shape, three build-relevant differences

- `cloudflare-module`: v2 inherits `minify: true` from `base-worker`, so terser runs. v3 sets `minify: false`. Both use ESM output with `inlineDynamicImports: false`, and both write `wrangler.json`, `package.json` and `package-lock.json` in `compiled`. Only v3 adds `rollupConfig.plugins: [cloudflareOutputRewrites()]`.
- `vercel`: v2 extends `node` (so externals are traced into the function directory). The function directory is `.vercel/output/functions/__fallback.func`. v3 uses `__server.func` and an entry-format choice (`vercel.{format}`).
- `node-server`: same entry concept. The differences are the externals and chunk layout above.

- Evidence: `V2/src/presets/cloudflare/preset.ts:140-198`, `V2/src/presets/_nitro/base-worker.ts:7`, `V2/src/rollup/config.ts:540-554` (terser with `keep_fnames`, `keep_classnames`); `V2/src/presets/vercel/preset.ts:19-50`. v3: `V3/src/presets/cloudflare/preset.ts:123-175`, `V3/src/presets/vercel/preset.ts:17-56`.
- Sentry relevance: on v2 `cloudflare-module`, the shipped worker is minified, so server stack traces depend on uploaded maps much more than on v3. The upload or debug-ID step must point to `functions/__fallback.func` on v2 Vercel and `__server.func` on v3. Code that hardcodes one name misses the other major.

### 8. Programmatic API for host frameworks

v2 exports `createNitro`, `build`, `prepare`, `copyPublicAssets`, `writeTypes`, `prerender`, `createDevServer`, `loadOptions`, `runTask` and `listTasks` from `nitropack` (alias `nitropack/core`). It also exports `getRollupConfig` from `nitropack/rollup`. v3 exports a similar set from `nitro/builder`, but without `writeTypes`. v3 adds `getBuildInfo`, `startPreview` and `deploy`. Nuxt 4.7.1 and vinxi 0.5.11 import from `nitropack` and call `createNitro` → `prepare`/`copyPublicAssets` → `build` → `prerender`.

In v2, `buildProduction` writes `.output/nitro.json` before it calls `compiled`. The dev watcher calls `compiled` on each `BUNDLE_END`.

- Evidence: `V2/src/core/index.ts:12-30`; `V2/package.json` exports `.`, `./core`, `./rollup` (`:17-44`); `V3/src/builder.ts:1-35`; `NPM/_nuxt_nitro-server_4.7.1/package/dist/index.mjs:14, 2061, 2358-2372`; `NPM/vinxi_0.5.11/package/lib/build.js:3, 110, 394`; `V2/src/core/build/prod.ts:40-82`; `V2/src/core/build/dev.ts:73-81`.
- Sentry relevance: a v2 Nitro module (`modules` or `nitro.hooks`) works the same way in Nuxt 4, SolidStart 1 and standalone v2, because all three call the same `createNitro`/`build` pair. `compiled` is the last hook that v2 `build()` calls, so it is the hook for post-build upload or debug-ID work. In dev it fires on every rebuild.

### 9. Dev server

v2 dev uses the `nitro-dev` preset: `sourceMap: true`, `externals.trace: false` (dependencies stay external with absolute paths), and `inlineDynamicImports: true`. Rollup watch writes `.nitro/dev/index.mjs`, and a `node:worker_threads` Worker runs it. There is no builder-free dev path.

v3 dev uses env-runner. Without rolldown installed, v3 can run with `builder: false`, and then `build:config` plugins do not apply.

- Evidence: `V2/src/presets/_nitro/nitro-dev.ts:5-14`; `V2/src/core/build/dev.ts:54-61`; `V2/src/core/dev-server/worker.ts:95-108`. v3: `V3/src/presets/_nitro/nitro-dev.ts`, `V3/src/config/resolvers/builder.ts:100-108`.
- Sentry relevance: on v2 dev, an SDK rollup plugin always runs and server maps always exist. On v3 dev, the plugin can be skipped. A dev-time code injection through a bundler plugin is reliable on v2 only.

## Open questions / for other tickets

- **Double bundling on v2 (ticket 10).** v2 names chunks from `<buildDir>/dist/server` as `chunks/app/*` and suppresses the "Unsupported source map comment" warning (`V2/src/rollup/config.ts:70-82, 157-163`). Rollup does not read input `//# sourceMappingURL` comments by itself. Does Nuxt 4 add a plugin that loads the Vite SSR maps, so the final maps chain to the `.vue`/`.ts` sources? Unverified.
- **Virtual-module `sources` form on v2 (ticket 14).** What do `\0`-prefixed virtual IDs look like in v2 `.map` files?
- **v3 `sourcemap: "hidden"` (ticket 04).** Does v3 pass a non-boolean value through to rolldown/rollup `output.sourcemap`?
- **SDK audit (ticket 17).** `packages/nuxt` writes the v2-only `sourceMap` key and assumes the default is `true`. Check how it behaves with Nuxt 5 (nitro v3).
- **Hook order on `compiled` (ticket 07).** Preset `compiled` hooks (wrangler config, Vercel function files) and module `compiled` hooks share one hook. Which runs first is not checked here.
