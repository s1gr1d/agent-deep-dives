# 04: Source map output of Nitro v3

Ticket: [04-source-map-output](../issues/04-source-map-output.md)

## Scope and sources

- Nitro `3.0.261211-rc`. I read the clone at `~/Documents/DEV/nitro-probes/_sources/git/nitro-v3` (commit `0008d73`, `package.json` version `3.0.261211-rc`). I checked each key claim against the published package in `~/Documents/DEV/nitro-probes/_sources/npm/nitro_3.0.261211-rc/package/dist/`. The code is the same.
- Vite `8.4.4` from `~/Documents/DEV/nitro-probes/_sources/npm/vite_8.4.4/`.
- Paths below use `$V3` = `~/Documents/DEV/nitro-probes/_sources/git/nitro-v3` and `$DIST` = `~/Documents/DEV/nitro-probes/_sources/npm/nitro_3.0.261211-rc/package/dist`.
- I did not build anything. A probe must confirm each item in "Claims for probes".

## Short answer

- `sourcemap` is `false` for production builds and `true` in dev. No in-scope preset changes the build default.
- With `sourcemap: true`, the bundler writes one `.map` file next to each server chunk, with a `//# sourceMappingURL` comment. The `sources` are relative to the `.map` file.
- By default, Nitro then removes `sourcesContent` and `x_google_ignoreList`, and empties `mappings` of maps that only point into `node_modules`. `experimental.sourcemapMinify: false` stops this. It is not enough with the `rollup` builder or with Vite 7, because there Nitro also sets `sourcemapExcludeSources: true`.
- In plugin mode, Nitro sets `build.sourcemap` of its own environments from `nitro.sourcemap`. The Vite root `build.sourcemap` has no effect on server maps.
- Nitro does not put server maps in the public dir. Client maps go to the public dir when Vite makes them, and Nitro serves them.

## Findings

### 1. Default: off for builds, on in dev

`NitroDefaults.sourcemap` is `false`. The `nitro-dev` preset sets `sourcemap: true`. The dev presets of Vercel and Cloudflare extend `nitro-dev`. `node-server`, `vercel` and `cloudflare-module` do not set `sourcemap` for builds.

Evidence:
- `$V3/src/config/defaults.ts:79` (`sourcemap: false`), same in `$DIST/_chunks/nitro.mjs:78`.
- `$V3/src/presets/_nitro/nitro-dev.ts:23` (`sourcemap: true`), same in `$DIST/_presets.mjs:46`.
- `$V3/src/presets/cloudflare/preset.ts:104` and `$V3/src/presets/vercel/preset.ts:95` (`extends: "nitro-dev"`).
- `$V3/src/config/loader.ts:133-145`: in dev, Nitro uses the dev variant of a preset, or `nitro-dev`.
- Docs: `$V3/docs/3.config/8.build.md:313-317` ("Default: `false`").

Sentry relevance: an SDK that uploads server maps must turn on `sourcemap` itself. Without that, a production build has no server maps.

### 2. Nitro passes `sourcemap` to the bundler unchanged

The type is `sourcemap: boolean`, but no code coerces the value. Nitro gives it as is to `output.sourcemap` (rolldown and rollup builders) and to Vite `build.sourcemap` (vite builder). So `"hidden"` and `"inline"` reach the bundler. Code that checks the option only tests for a truthy value.

Evidence:
- Type: `$V3/src/types/config.ts:1012-1017`. Docs point to Rollup `output.sourcemap` (`$V3/docs/3.config/8.build.md:317`).
- Rolldown: `$V3/src/build/rolldown/config.ts:74`. Rollup: `$V3/src/build/rollup/config.ts:73`. Vite: `$V3/src/build/vite/env.ts:28` (nitro env) and `:96` (service envs).
- Truthy checks: `$V3/src/build/plugins.ts:81`, `$V3/src/build/vite/bundler.ts:35`, `$V3/src/presets/vercel/build-output.ts:33`.
- No assignment to `options.sourcemap` exists in `$V3/src` (grep).
- Rolldown docs: `"hidden"` writes the map file and leaves out the link (https://rolldown.rs/reference/OutputOptions.sourcemap).

Sentry relevance: `@sentry/nitro` and `@sentry/tanstackstart-react` set `sourcemap: "hidden"` (`packages/nitro/src/sourceMaps.ts`, `packages/tanstackstart-react/src/vite/nitroSourceMaps.ts`). This works by the code above, but it is outside the public type and a future Nitro version can break it. **Unverified at runtime.**

### 3. Which bundler gets the option, per integration mode

- CLI mode: the default builder is `rolldown` (`$V3/src/config/resolvers/builder.ts:89-98`). If a `vite.config.*` file contains `nitro(`, a build uses the `vite` builder (`:55-62`).
- Plugin mode: the plugin sets `builder: "vite"` (`$V3/src/build/vite/plugin.ts:521`). Vite 8 uses rolldown, Vite 7 uses rollup (`ctx._isRolldown`, `plugin.ts:80`).
- Embedded mode: `createNitro()` runs the same builder resolution, so the rules of CLI mode apply.

Sentry relevance: source map behavior has three code paths (rolldown builder, rollup builder, vite builder with rolldown or rollup). Findings 5 and 7 differ between them.

### 4. Plugin mode: only `nitro.sourcemap` controls server maps

Nitro sets `build.sourcemap` on the `nitro` environment and on each service environment (for example `ssr`) from `nitro.options.sourcemap`. Vite copies the root `build` options into each environment as defaults, then merges the environment config on top. `mergeConfigRecursively` skips only `null` and `undefined`, so an environment `false` replaces a root `true`. The client environment gets no `sourcemap` from Nitro.

Vite lets `rolldownOptions.output.sourcemap` override `build.sourcemap`, with a warning. Nitro copies `nitro.rolldownConfig` into the environment `rolldownOptions`, so `nitro.rolldownConfig.output.sourcemap` can also turn maps on. But `nitro:sourcemap` and `nitro:service-sourcemap` then do not run (finding 10).

Evidence:
- `$V3/src/build/vite/env.ts:23-28` and `:89-97`.
- Vite: `$VITE/dist/node/chunks/node.js:38543-38556` (`getDefaultEnvironmentOptions` uses `build: config.build`), `:38764-38785` (env config merged over defaults), `:4544-4555` (`if (value == null) continue`), `:35518-35544` (warning, and `...output` after `sourcemap: options.sourcemap`). `$VITE` = `~/Documents/DEV/nitro-probes/_sources/npm/vite_8.4.4/package`.

Sentry relevance: an SDK Vite plugin must set `nitro.options.sourcemap` (for example from a Nitro module `setup`), not Vite `build.sourcemap`. Otherwise the server has no maps, or it has maps that stop at the intermediate service files.

### 5. `sourcemapMinify` (on by default) strips the maps

When `sourcemap` is truthy in a production build, Nitro adds the `nitro:sourcemap` plugin. In `generateBundle`, for each `.map` asset, with `minify` on, it:
- deletes `sourcesContent`,
- deletes `x_google_ignoreList`,
- sets `mappings` to `""` when every entry in `sources` contains `node_modules`. An empty `sources` array also matches.

`minify` is on unless `experimental.sourcemapMinify === false`. The type only allows `false`. Nitro also tells the bundler not to make `sourcesContent` when the plugin will delete it (`excludeSourcemapSources`).

Evidence:
- `$V3/src/build/plugins/sourcemap.ts:11-17` (condition) and `:48-68` (deletions). Same in `$DIST/_build/common.mjs:11790-11823`.
- Registration: `$V3/src/build/plugins.ts:80-88`.
- Type and docs: `$V3/src/types/config.ts:397-402`, `$V3/docs/3.config/2.features.md:87-89`.
- Tests: `$V3/test/unit/sourcemap.test.ts:50-125`.
- Rollup emits `.map` files as assets in the bundle since 3.0 (#4605, https://github.com/rollup/rollup/blob/master/CHANGELOG-3.md), so `generateBundle` sees them.

Sentry relevance: with the default, Sentry gets maps without source code, so it shows no context lines. Frames in pure library chunks (`_libs/*.mjs`) stay unmapped. Every SDK must set `experimental.sourcemapMinify: false`. The Nitro, Nuxt and TanStack Start SDKs do this today.

### 6. Virtual module sources get a `virtual:` prefix

The same plugin always rewrites `sources` of virtual modules (for example `#nitro/virtual/app`) to `virtual:<id>`, also when `minify` is off. It writes the map again only when something changed.

Evidence: `$V3/src/build/plugins/sourcemap.ts:35-46`, `:79-90`; test `$V3/test/unit/sourcemap.test.ts:127-162`.

Sentry relevance: some `sources` entries are not file paths. An upload tool that reads source files from disk must skip `virtual:` entries. Stack frames that map into virtual modules show `virtual:` paths.

### 7. `sourcesContent` with `sourcemapMinify: false` depends on the builder

| Builder | Nitro default for `sourcemapExcludeSources` | Does the user value win? | Result with `sourcemapMinify: false` only |
| --- | --- | --- | --- |
| CLI `rolldown` | `excludeSourcemapSources()`, so `false` | yes, `defu(user, config)` | content kept |
| CLI `rollup` | always `true` | yes, `defu(user, config)` | **content missing** |
| `vite` + rolldown (Vite 8) | `excludeSourcemapSources() \|\| undefined` | yes | content kept |
| `vite` + rollup (Vite 7) | `true`, in the first `defu` argument | **no** | **content missing** |

With Vite 7, only a mutation in the `build:config` hook can change the value. Nitro calls that hook after it makes the bundler config.

Evidence:
- Rolldown: `$V3/src/build/rolldown/config.ts:74-87`. Rollup: `$V3/src/build/rollup/config.ts:73-80`.
- Vite: `$V3/src/build/vite/bundler.ts:62-79` (rolldown, with the comment that the user value still applies) and `:105-116` (rollup, `sourcemapExcludeSources: true` first). Same in `$DIST/_chunks/nitro6.mjs:40` and `:59`.
- Hook: `$V3/src/build/vite/plugin.ts:622-629`.
- Test of the rolldown cases only: `$V3/test/unit/sourcemap.test.ts:186-224`.
- Vite 7 is a supported peer: `compatiblePackages.vite.versions: "^7 || ^8"` in `$DIST/../package.json`.

Sentry relevance: in plugin mode with Vite 7, server maps have no `sourcesContent` even when the SDK sets `sourcemapMinify: false` and `rollupConfig.output.sourcemapExcludeSources = false` (the Nuxt SDK does the latter, `packages/nuxt/src/vite/sourceMaps.ts:447-450`). The fix point is the `build:config` hook. **Unverified at runtime.**

### 8. Where `.map` files land

Each `.map` file is next to its chunk in `output.serverDir`:
- `node-server`: `.output/server/` (`$V3/src/config/defaults.ts:16-19`).
- `vercel`: `.vercel/output/functions/__server.func/` (`$V3/src/presets/vercel/preset.ts:28-31`).
- `cloudflare-module`: `.output/server/`. The preset changes only `publicDir` (`$V3/src/presets/cloudflare/preset.ts:126-129`).

Chunks, and so maps, are in subfolders such as `_libs/`, `_routes/`, `_chunks/`, `_ssr/`, `_virtual/` (`$V3/src/build/chunks.ts:66-152`). In plugin mode, Vite also writes service output and maps to `node_modules/.nitro/vite/services/<name>/` (`$V3/src/build/vite/env.ts:97`, `buildDir` default at `$V3/src/config/defaults.ts:15`). These are intermediate files. They do not ship.

Sentry relevance: upload from `output.serverDir`, recursively. Do not upload `node_modules/.nitro/vite/services/`. Its maps describe files that do not deploy.

### 9. `sources` are relative to the `.map` file

Nitro sets no `sourceRoot` and no `sourcemapPathTransform` for rollup or rolldown, so the bundler default applies: each `sources` entry is a relative path from the `.map` file's folder to the source file. Nitro's own e2e test resolves each source with `resolve(serverDir, dirname(file), source)` and expects the file to exist.

The paths go up out of `.output/server/...` into the project (for example `../../../server/routes/x.ts`). If you copy `.output` to another place (Docker, deploy), the paths no longer point to files on disk. Their structure stays the same.

The vite builder can emit sources that are not files, such as `__vite-optional-peer-dep:*`. The same e2e test skips the vite builder for this reason.

Evidence:
- `$V3/test/tests.ts:972-993` (test and the skip comment).
- Rollup docs: "`relativeSourcePath` is a relative path from the generated `.map` file to the corresponding source file" (https://rollupjs.org/configuration-options/#output-sourcemappathtransform).
- No `sourcemapPathTransform` in `$V3/src/build/rolldown`, `$V3/src/build/rollup`, `$V3/src/build/vite` (grep). The rspack builder has its own path transform (`$DIST/_build/shared.mjs:187`), which is out of scope.

Sentry relevance: relative sources are correct for Sentry when it matches maps by debug ID or by URL. A tool that reads source files from disk (for example to fill in `sourcesContent`) must run before `.output` moves.

### 10. Double bundling: Nitro chains service maps itself

In plugin mode, Nitro bundles the output of each service environment (for example `ssr`) again. When `sourcemap` is truthy in a build, the `nitro:service-sourcemap` plugin loads `<file>.map` for each file under `vite/services/`, so the final map goes back to the original sources. Without it, the final map stops at the intermediate file.

Evidence: `$V3/src/build/plugins/service-sourcemap.ts:4-25`; registered at `$V3/src/build/vite/bundler.ts:35-37`; same in `$DIST/_chunks/nitro6.mjs:18`.

Sentry relevance: the TanStack Start SDK has its own plugin for the same job (`makeComposeNitroServiceSourceMapsPlugin`). On this Nitro version both `load` hooks match the same ids, and the first one wins. The Sentry plugin may now be redundant.

### 11. The `//# sourceMappingURL` comment stays

With `sourcemap: true`, rollup, rolldown and Vite add the comment to each chunk (Rollup 3 changelog: "sourcemap comments are contained in the emitted files", #4605). Only `"hidden"` leaves it out. Nitro never sets `"hidden"` itself. The output hooks in Nitro (`nitro:server-main`, `nitro:externals`, `nitro:oxc` minify, `nitro:cloudflare-output-rewrites`) change code in `renderChunk`. They do not remove the comment, because the bundler adds it after `renderChunk`.

Evidence: hooks at `$V3/src/build/plugins/server-main.ts:7-13`, `$V3/src/build/plugins/externals.ts:268-296`, `$V3/src/build/plugins/oxc.ts:38-45`, `$V3/src/presets/cloudflare/output-plugins.ts:28-64`. **Unverified at runtime** for each preset. Post-build steps of presets belong to ticket 06.

Sentry relevance: with `sourcemap: true`, deployed server files point to their maps. On Node, that only matters if something reads them at runtime (finding 13). Use `"hidden"` when the maps should not be linked.

### 12. `nitro:server-main` can shift line 1 of the entry chunk

`nitro:server-main` adds `globalThis.__nitro_main__ = import.meta.url; ` (45 characters) before the first line of each entry chunk. It returns `map: null`. The Rollup docs say `map: null` keeps existing maps only "if the transformation does not move code". Here the code on line 1 moves 45 columns to the right. The plugin runs in all builders (`baseBuildPlugins`).

Evidence: `$V3/src/build/plugins/server-main.ts:4-16`, `$V3/src/build/plugins.ts:46-47`, `$DIST/_build/common.mjs:15276-15280`. Rollup docs: https://rollupjs.org/plugin-development/#transform.

Sentry relevance: frames on line 1 of `index.mjs` can map to a wrong column. In an unminified build, line 1 is usually an import, so the risk is small. With `minify: true`, most of the entry chunk is on one line, so most frames in `index.mjs` can be wrong. **Unverified.** A probe must check it.

### 13. Vercel turns on runtime source map support

When `sourcemap` is truthy, the Vercel preset writes `shouldAddSourcemapSupport: true` into `.vc-config.json`. Vercel describes it as "Enables source map support for stack traces at runtime". The maps ship inside the function folder, which is private.

Evidence: `$V3/src/presets/vercel/build-output.ts:33`, `$DIST/_presets.mjs:1993`. Docs: https://vercel.com/docs/build-output-api/v3/primitives (Node.js config).

Sentry relevance: on Vercel, `error.stack` can already hold original `.ts` locations when the SDK reads it. Then frames do not match the uploaded maps or their debug IDs. With `"hidden"`, there is no comment, and Vercel's support may not find the maps. **Unverified**: how Vercel's launcher finds maps.

### 14. Cloudflare: wrangler does not bundle again

For `cloudflare-module`, Nitro writes `no_bundle: true` into the wrangler config (unless the user set it) and an `ESModule` rule for `**/*.mjs` and `**/*.js`. So the Nitro output is the deployed code, and the Nitro maps stay valid. `.map` files do not match the module rule. Nitro does not set `upload_source_maps`.

Evidence: `$V3/src/presets/cloudflare/utils.ts:403-416`.

Sentry relevance: maps in `.output/server/` describe the code that runs on Cloudflare. Upload from there. **Unverified**: whether wrangler uploads `.map` files when the user sets `upload_source_maps`.

### 15. Client maps: Nitro moves them into the public dir and serves them

In plugin mode, Nitro sets `outDir` of each client environment to `output.publicDir` (`.output/public`, `.vercel/output/static`, or `.output/public` for `cloudflare-module`). Nitro does not set client `build.sourcemap`, so the Vite default (`false`) or the user value applies. Nitro copies public assets with the glob `**` minus `ignore`. It has no `.map` filter. So client `.map` files go to the public output, into the public asset manifest, and are served. On Vercel, the CDN serves `static/`.

The Nitro runtime handles a missing public file as absent, not as an error. The code comment names removed source maps as a reason.

Evidence:
- `$V3/src/build/vite/plugin.ts:159-176` (client `outDir`).
- `$V3/src/build/assets.ts:26-47`, `:72-106` (copy and glob).
- `$V3/src/build/virtual/public-assets.ts:258-266` (comment, `ENOENT` handling).

Sentry relevance: client maps in the public dir are public unless deleted after upload. Deleting them after the build is safe for the Nitro runtime. The SDK must delete them from `output.publicDir`, not from Vite's root `build.outDir`.

### 16. No Nitro path writes server maps into the public dir

`output.serverDir` and `output.publicDir` are separate in all three presets. The `nitro:asset-urls` plugin drops other assets of server environments, but keeps `.map` files, which stay in the server output. Server environments set `copyPublicDir: false`.

Evidence: `$V3/src/build/plugins/asset-urls.ts:64-77`, `$V3/src/build/vite/env.ts:30`, `:99`. One edge: a user root `build.outDir` becomes a public asset dir (`$V3/src/build/vite/plugin.ts:602-609`). Nitro copies all of its files into `output.publicDir`. **Unverified** (absence of a code path).

Sentry relevance: with default output dirs, server maps are not public. A custom `build.outDir` that holds old server output can make them public.

### 17. Dev mode (light pass)

In dev, the `nitro-dev` preset turns maps on, and the output goes to `node_modules/.nitro/dev` (`$V3/src/presets/_nitro/nitro-dev.ts:7-12`). `nitro:sourcemap` does not run in dev, so maps keep `sourcesContent`. `nitro:service-sourcemap` does not run in dev either. In CLI dev without `rolldown` installed, Nitro runs without a builder (`$V3/src/config/resolvers/builder.ts:100-108`), so there are no maps. In plugin dev, Vite's module runner loads the code, and `build.sourcemap` does not apply.

Sentry relevance: dev maps are not an upload target. Ticket 15 covers dev mode.

## Claims for probes

1. A production build without config has no `.map` files in `output.serverDir` (all three presets).
2. `sourcemap: true` gives `.map` next to each chunk, a `//# sourceMappingURL` comment, no `sourcesContent`, no `x_google_ignoreList`, and `mappings: ""` in pure `_libs/` maps.
3. `sourcemap: "hidden"` gives `.map` files and no comment in all builders (rolldown, vite + Vite 8).
4. `experimental.sourcemapMinify: false` keeps `sourcesContent` with the rolldown builder and with Vite 8.
5. With Vite 7 in plugin mode, `sourcemapMinify: false` plus `rollupConfig.output.sourcemapExcludeSources: false` still gives maps without `sourcesContent`.
6. With the rollup builder (`builder: "rollup"`), `sourcemapMinify: false` alone gives maps without `sourcesContent`.
7. In plugin mode, Vite root `build.sourcemap: true` alone gives no server maps.
8. In plugin mode, the final server maps point to original sources (for example `src/routes/...`), not to `node_modules/.nitro/vite/services/...`.
9. Each `sources` entry resolves, relative to the map folder, to a file that exists at build time (except `virtual:` and Vite helper ids).
10. Line 1 of `index.mjs` maps to wrong columns because of `nitro:server-main`. Check with a source map consumer, with `minify: false` and `minify: true`.
11. On `vercel`, `.vc-config.json` has `shouldAddSourcemapSupport: true` when maps are on.
12. With client `build.sourcemap: true`, `.map` files are in `output.publicDir` and a request to the deployed server returns them.
13. No `.map` file appears in `output.publicDir` when only server maps are on.

## Open questions / for other tickets

- Ticket 06: Vercel copies or links `__server.func` for ISR, `functionRules` and observability routes (`$V3/src/presets/vercel/build-output.ts:52-160`). Each copy holds `.map` files. `vercel.functions.excludeFiles` can remove them. Upload once or per function?
- Ticket 07: `nitro:sourcemap` runs in `generateBundle` and writes `asset.source` again only when it changed. A debug ID plugin that edits maps in `generateBundle` or `writeBundle` must run in the right order around it. User `buildPlugins` with `enforce: "post"` run after it (`$V3/src/build/plugins.ts:93-99`).
- Ticket 15 or runtime: the Nitro dev error handler rewrites `error.stack` in place with source-mapped frames (`$V3/src/runtime/internal/error/_stack.ts:22-49`, called from `$V3/src/dev/app.ts:48`). If the Sentry SDK captures after that, it gets mapped frames in dev.
- Ticket 05 or 14: with `mappings: ""` in `_libs/` maps, library frames stay at `.output/server/_libs/*.mjs`. These paths do not contain `node_modules`. Does the SDK then mark them `in_app`?
- Ticket 17: `@sentry/tanstackstart-react` composes service maps itself. Nitro `3.0.261211-rc` does the same in `nitro:service-sourcemap`. Check for double work or conflict.
- Ticket 09: does nitropack 2.14 have the same `sourcemapMinify` and `sourcemapExcludeSources` defaults?
- Out of scope here: the `rspack` and `bun` builders exist in this version. Rspack uses `devtool: "nosources-source-map"` when sources are excluded (`$DIST/_build/shared.mjs:1052`). Bun uses `"linked"` (`$DIST/_build/shared2.mjs:529`).
