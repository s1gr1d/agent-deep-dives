# Nitro build-side reference

Synthesis of the research effort on how Nitro builds. Written for maintainers of the Sentry JavaScript SDK. Ticket: [19-write-reference](issues/19-write-reference.md). Map: [map.md](map.md).

## How to read this

- **Versions.** `nitro` 3.0.261211-rc is the main subject. `nitropack` 2.14.0 appears only as a delta. Hosts: Nuxt 4.7.1 and 5.0.0-alpha.0, SolidStart 1.5.1 (vinxi 0.5.11) and 2.2.5, TanStack Start 1.170.1. Vite 8.4.4, with Vite 7 where it changes source maps.
- **Presets in scope.** `node-server`, `vercel`, `cloudflare-module`.
- **Terms.** This file uses the terms of [CONTEXT.md](CONTEXT.md) exactly: Integration mode (CLI mode, Plugin mode, Embedded mode), Builder, Host framework, Standalone, Preset, Double bundling, SDK implication, Tier.
- **v2 deltas.** Each section describes v3 first. A block that starts with **v2 delta** gives the nitropack 2.14.0 difference.
- **Evidence.** This file has no evidence of its own. Each section names the research files that hold the file and line references, the probe commands and the `Sentry relevance:` lines. "F7" means finding 7 of that file.
- **Confidence words.** "Probe" means that a probe build or run showed the fact. "Code" means that a research file read the source and nothing ran. "Unverified" means that the research file says so.
- **Probes** live outside the repo, in `~/Documents/DEV/nitro-probes/`. Overviews: `STANDALONE-PROBES-SUMMARY.md` (30 variants, 12 Wrangler dry runs) and `HOST-PROBES-SUMMARY.md` (14 host variants).

## Summary

1. **Server source maps are off by default in v3.** `sourcemap` defaults to `false` for builds. The SDK must turn them on. v2 has them on by default (`sourceMap: true`). v3 ignores the v2 `sourceMap` key.
2. **The integration mode does not choose the builder.** The builder is `rolldown` by default. `nitro build` switches to `vite` when a `vite.config.*` file contains the literal text `nitro(`. Read `nitro.options.builder`. Do not guess from the command.
3. **Vite plugins reach server code only with the `vite` builder.** A Nitro module (`buildPlugins`, `build:config`, `compiled`) reaches the server bundle with every builder.
4. **Plugin mode bundles SSR code two times.** Vite builds the `ssr` service to `node_modules/.nitro/vite/services/ssr/`. The `nitro` environment then bundles that output again into `.output/server/_ssr/`. On 3.0.261211-rc, `nitro:service-sourcemap` joins the two maps when `sourcemap` is on.
5. **Inject debug IDs only in the bundler run that writes `.output/server`.** A debug ID from the `ssr` service build survives as a stale snippet in the final chunk and does not match the final file.
6. **Upload in a Nitro module `compiled` hook.** Preset post-steps run there first. Rolldown and rollup CLI builds never call `closeBundle`. With the `vite` builder, `close` runs before `compiled`, and `nitro.json` does not exist yet in `compiled`.
7. **Default v3 maps have no `sourcesContent`.** `nitro:sourcemap` deletes it and empties the `mappings` of `_libs/*` maps that hold only `node_modules` code. `experimental.sourcemapMinify: false` keeps the content with rolldown and Vite 8, but not with the `rollup` builder or Vite 7.
8. **v3 bundles almost every dependency**, including `@sentry/node` and OpenTelemetry, into `_libs/*` chunks. v2 keeps dependencies external and traces them into `.output/server/node_modules`.
9. **Bundled libraries and externals run before a `polyfills` init.** Only `node --import` or a dynamic entry wrapper (`await import()` of the original entry) runs init before all dependency code. The wrapper works on Node, Vercel and local workerd.
10. **On Vercel, visible server maps change `Error.stack`.** Nitro writes `shouldAddSourcemapSupport: true`, and the launcher adds `--enable-source-maps`. Frames arrive pre-mapped, with paths such as `/server/utils/x.ts`.
11. **On `cloudflare-module`, v3 deploys its output unchanged** (`no_bundle: true`). v2 lets Wrangler bundle the output again with esbuild. That second bundle drops every `//# debugId=` comment.
12. **Prerendering runs the app at build time.** A second Nitro instance (`nitro-prerender`) bundles and runs the app, so a Sentry init runs on the build machine. Module build hooks fire on both instances.
13. **The Nuxt major does not fix the Nitro major.** Nuxt 4 can run Nitro 3, and Nuxt 5 can run Nitro 2. The hook order follows the Nitro major and the server builder, not the Nuxt major.
14. **Two hosts break the map chain.** SolidStart 1 maps stop at `.vinxi/build`. SolidStart 2 maps break when Nitro `sourcemap` is `true`, because `vite-plugin-solid` runs Babel on the service files again and Babel reads their maps from disk.

## 1. How a Nitro build runs

Detail: [research 01][r01], [research 02 F7][r02], [research 06][r06], [research 07][r07].

### CLI mode runs five stages

`nitro build` with the `rolldown` or `rollup` builder runs these steps in this order:

| # | Step | What it does |
| --- | --- | --- |
| 1 | `createNitro()` | Loads the config with c12. The preset is a config layer below the user config. 18 resolvers fill the options, and one picks the builder. Modules install here. |
| 2 | `prepare()` | Deletes and creates `output.dir`, `output.publicDir` and `output.serverDir`. |
| 3 | `copyPublicAssets()`, `prerender()` | Prerender builds and runs a second Nitro instance (section 8). |
| 4 | `build:before` | The preset can still change `entry`, `plugins` and `polyfills` here. |
| 5 | `build:config` | Gets `{ builder, rolldown \| rollup }`. The type docs call it the "last chance" to change the bundler config. The deprecated `rollup:before` runs from a shim inside it. |
| 6 | Bundle and write | `buildEnd` (nf3 traces externals into `serverDir`), `renderChunk`, `generateBundle`, write, `writeBundle`. Nitro never calls `bundle.close()`, so `closeBundle` never runs. |
| 7 | `writeBuildInfo()` | Writes `nitro.json` and `node_modules/.nitro/last-build.json`. |
| 8 | `compiled` | Preset post-steps run here (section 6). |
| 9 | `close` | From `nitro.close()`. Compresses public assets. |

The bundle entry is the preset runtime file, not user code. User code enters through `#nitro/virtual/*` modules that Nitro renders from the options. Every in-scope preset entry imports `#nitro/virtual/polyfills` on line 1.

### The `vite` builder runs the same hooks in another order

The `vite` builder runs in plugin mode, and in `nitro build` when the text sniff picks Vite.

| # | Step |
| --- | --- |
| 1 | Vite `config` hook of `nitro:init`: `createNitro`, then `build:before`, then `build:config`. No environment has built yet. |
| 2 | `buildApp` with `order: "pre"` (`nitro:prepare`): cleans the output. |
| 3 | `buildApp` with `order: "post"` (`nitro:main`): builds `client`, `ssr` and other services, unless a host built them already. |
| 4 | `copyPublicAssets`, `prerender`, then `vite:compile:before`. |
| 5 | Build of the `nitro` environment to `.output/server` (`generateBundle`, `writeBundle`, `closeBundle`). |
| 6 | `nitro.close()`, so `close` runs. |
| 7 | `compiled`. |
| 8 | `compressPublicAssets`, then `writeBuildInfo` (`nitro.json`). |
| 9 | Other `buildApp` `post` hooks that come after `nitro()` in the plugin array. |

### Hook facts that hold in every builder

- `build:before`, `build:config` and `compiled` exist for every builder. `rollup:before` fires for `rollup`, `rolldown` and `vite`, but not for `rspack` and `bun`.
- Config layers merge hooks so that all of them run, lowest priority first. Preset hooks run before user config hooks. Module hooks register after both. So a module `compiled` hook sees the output after the preset post-steps. The order rests on a code comment and registration order. No probe checked it for presets.
- Nitro does not pin a bundler. It resolves `rolldown`, `rollup` and `vite` from the project, so two apps on one Nitro version can use different rolldown versions.

### The builder comes from a text sniff

`resolveBuilder` takes the `builder` option, then `NITRO_BUILDER`, then `vite` if Vite is installed and a `vite.config.{ts,mts,cts,js,mjs,cjs}` contains the text `nitro(`. Under Bun without `rolldown` and `vite`, it takes `bun`. Else production builds use `rolldown`. Dev without `rolldown` and without bundler config falls back to `builder: false`. A wrapper that calls `nitro()` under another name gets `rolldown`, and every Vite plugin is skipped.

### Bundler config merges put user plugins first

Nitro computes `defu(rolldownConfig, rollupConfig, nitroDefaults)`. Plugins from `rolldownConfig` and `rollupConfig` therefore come before Nitro's own plugins. A plugin pushed into the config in `build:config` comes last. A scalar user value, such as `output.sourcemap: false`, replaces Nitro's value. `buildPlugins` orders `enforce: "pre"` plugins first and `enforce: "post"` plugins last. Only `resolveId`, `load` and `transform` work with every builder.

### Output layout

Chunk names have no content hash. The same file name can hold different code in two builds.

| Path in `output.serverDir` | Content |
| --- | --- |
| `index.mjs` | Entry chunk |
| `_runtime.mjs` | Rolldown runtime, rollup commonjs helpers |
| `_libs/<pkg>[+<pkg>].mjs` | Bundled `node_modules` code |
| `_routes/`, `_tasks/`, `_virtual/`, `_raw/`, `_wasm/` | Route handlers, tasks, virtual modules, raw and wasm assets |
| `_build/` | Code from `buildDir`, for example Nuxt SSR output in embedded mode |
| `_ssr/` | Vite service output, bundled again |
| `_chunks/` | All other chunks |
| `node_modules/`, `package.json` | Traced externals (Node presets only) |

`nitro.json` holds `preset`, `serverEntry`, `publicDir`, versions and some preset keys. It holds no file list and no source map setting.

| Preset | Server dir | Public dir | Extra files |
| --- | --- | --- | --- |
| `node-server` | `.output/server` | `.output/public` | `.output/nitro.json` |
| `vercel` | `.vercel/output/functions/__server.func` | `.vercel/output/static/<baseURL>` | `config.json`, `.vc-config.json`, extra `.func` dirs |
| `cloudflare-module` | `.output/server` | `.output/public/<baseURL>` | `server/wrangler.json`, `.output/package.json`, `<rootDir>/.wrangler/deploy/config.json` |

> **v2 delta.** Rollup only, one code path. Hooks: `build:before`, `rollup:before` (the config hook, with the live config object), `compiled`, then `close` from the CLI. No `build:config`, no `buildPlugins`, no `vite:compile:before`, no plugin mode. TypeScript goes through esbuild (`es2019`), not oxc. Chunks go to `chunks/{build,app,nitro,routes,tasks,_}/`. `nitro.json` is written before `compiled`. Detail: [research 09][r09].

## 2. Integration modes and builders

Detail: [research 02][r02], [research 07][r07].

### Mode and builder are two separate choices

| Entry point | Config files read | Builder | Server bundling passes |
| --- | --- | --- | --- |
| `nitro build` (CLI mode) | `nitro.config.*`, `.nitrorc`, `package.json#nitro` | `rolldown` (default), `rollup`, `rspack`, `bun` | 1 |
| `nitro build` with `nitro(` in `vite.config` | as above, plus the Vite part of `vite.config` | `vite` | services 2, Nitro-only code 1 |
| `vite build` with `nitro()` (plugin mode) | `vite.config.*` and `nitro.config.*` | `vite` | services 2, Nitro-only code 1 |
| Host calls `createNitro` and `build` (embedded mode) | host config, plus `nitro.config.*` at Nitro `rootDir` | any | 1 Nitro pass, plus the host's own bundle |
| Host passes its Nitro instance to `nitro/vite` | host config | `vite` | as plugin mode |

Embedded mode is the CLI pipeline with a host that owns the config and the step order. `nitro/builder` exports the same `createNitro`, `prepare`, `copyPublicAssets`, `prerender` and `build` that the CLI calls. Nuxt 5 alpha uses either embedded mode or plugin mode, by a setting (section 7).

### Plugin slots per builder

| Plugin slot | `rolldown` or `rollup` | `vite` | `builder: false` |
| --- | --- | --- | --- |
| Vite `plugins` | no | yes, every environment unless `applyToEnvironment` filters it | no |
| `rolldownConfig` or `rollupConfig` plugins | yes, user first | yes, `nitro` environment only | no |
| `buildPlugins` | yes | yes, `nitro` environment only | `resolveId`, `load`, `transform` only |
| `build:config` hook | yes | yes, the object becomes the `nitro` environment options | no |
| Nitro modules | yes | yes, plus Vite plugins with a `nitro` key | yes |

### When the difference matters

- `closeBundle` never runs for plugins in Nitro's bundler config with the `rolldown` or `rollup` builder. Nitro calls `write()` and never `close()`. With the `vite` builder, Vite closes each environment bundle, so `closeBundle` runs. Work in `closeBundle` is lost in CLI mode, in Nuxt 4, and in Nuxt 5 + Nitro 2 (probe, [research 23 F5][r23]).
- In plugin mode, `close` runs before `compiled`. In CLI mode, `close` runs after `compiled`. Upload or cleanup in `close` runs before the preset post-steps in plugin mode.
- With the `vite` builder, `nitro.json` does not exist in `compiled`. A hook that reads `nitro.json` must read `nitro.options` instead (probe, [research 23 F6][r23]).
- `build:config` runs before the client build with `vite`, and after prerender in CLI mode.
- `vite:compile:before` fires only with `vite`.
- `nitro build` with the `vite` builder injects its own `nitro()` plugin, and the user's `nitro()` returns `[]`. Inline `nitro({...})` options, except `vite` and `services`, then do not apply. A setting that must hold under both commands belongs in a Nitro module or `nitro.config` (code, not probed).
- `nitro dev` never runs Vite. Dev-time injection through a Vite plugin is missing there.

> **v2 delta.** v2 has no builder choice and no plugin mode. A rollup plugin is the only bundler integration point. A plugin in `rollupConfig.plugins` comes first in the array, so it sees TypeScript before esbuild. A plugin pushed in `rollup:before` runs after all Nitro plugins. Nuxt 4 and SolidStart 1 (vinxi) use v2 in embedded mode. Detail: [research 09 F1 to F3, F8][r09].

## 3. Vite Environment API in plugin mode

Detail: [research 03][r03], [research 02 F5, F9][r02], [research 23 F1, F2][r23].

### Environments and build order

- Nitro adds a `nitro` environment, one environment per Nitro service (usually `ssr`), and `client`. Nitro also registers any other server environment with a string input as a service. If the user sets no `ssr` service, Nitro looks for an `entry-server` file.
- The `nitro` environment has the final server code. Its input is `nitro.options.entry`, and its output is `output.serverDir`. In production it sets `resolve.noExternal: true`, and Nitro's externals plugin decides what stays external.
- Service environments write to `<buildDir>/vite/services/<name>/` (default `buildDir` is `node_modules/.nitro`). They keep Vite's default externals and externalize `nitro/*`. These files do not ship.
- Without host build hooks, the build order is `ssr`, then `client`, then `nitro`. SolidStart 2 and TanStack Start build `client`, then `ssr`, in their own `builder.buildApp`. Nitro skips environments that are built already. The `nitro` environment always builds last.
- In production, `#nitro/virtual/services` loads each service with `import()` inside `fetch()`, on the first request that needs it.

### `sharedConfigBuild: true` gives one plugin instance for all environments

Nitro forces `builder.sharedConfigBuild: true`. Vite then resolves the config once and reuses the same plugin objects in every environment. `sharedDuringBuild` has no effect. Plugin state such as "files to upload" or "upload done" leaks between environments unless the plugin keys it by `this.environment`. The same plugin without Nitro gets one instance per environment.

Two more effects:

- A change to the top-level `build` in `configResolved` reaches no environment. A change in a `config` hook reaches an environment only where that environment does not set the key.
- Nitro sets `build.sourcemap` on the `nitro` environment and on every service environment from `nitro.options.sourcemap`. A top-level `build.sourcemap` reaches only `client`. The probe `viteroot-sourcemap` shows one client map and no server map.

### Hook counts for a plugin without `applyToEnvironment`

| Hook | Runs in a typical `ssr` + `client` + `nitro` build |
| --- | --- |
| `config`, `configResolved`, `buildApp` | once |
| `configEnvironment` | once per environment |
| `buildStart`, `resolveId`, `load`, `transform`, `renderChunk`, `generateBundle`, `writeBundle`, `closeBundle` | once per built environment, three output folders |

`applyToEnvironment` limits a plugin, for example to `nitro` and `client`. A plugin that `applyToEnvironment` returns loses its `config`, `configEnvironment`, `configureServer` and `configResolved` hooks. `buildApp` hooks ignore `applyToEnvironment` and follow the plugin array order.

### Plugin order inside the `nitro` environment

Nitro passes its own plugins as `build.rolldownOptions.plugins` of the `nitro` environment. Vite runs them after normal user plugins and before `enforce: "post"` user plugins. So the order is: `enforce: "pre"` user plugins, Vite core, normal user plugins, Nitro's plugins, `enforce: "post"` user plugins. A Sentry `renderChunk` or `generateBundle` runs after Nitro's plugins only with `enforce: "post"` or `order: "post"`.

Plugins in `nitro.options.rollupConfig.plugins` run in the `nitro` environment only, not in `client` or `ssr` (probe, Nuxt 5, [research 23 F1][r23]).

### Double bundling and `nitro:service-sourcemap`

The `nitro` build imports each service entry and bundles the service output again. When `nitro.options.sourcemap` is truthy in a build, `nitro:service-sourcemap` loads `<file>.map` for each file under `vite/services/`, so the final map chains back to the original sources. In dev the plugin does not run. Probes confirm the chain for plain Vite 8 and Vite 7 apps, Nuxt 5 and TanStack Start: 0 final `sources` point into the service folder ([research 14 claim 3][r14]).

`@sentry/tanstackstart-react` has its own join plugin (`makeComposeNitroServiceSourceMapsPlugin`). On 3.0.261211-rc both `load` hooks match the same ids, and the first one wins. Nitro versions before 3.0.261211-rc have no join (P2-7).

### A Vite plugin can carry a Nitro module

Nitro installs the `nitro` property of every user Vite plugin as a Nitro module, before it creates the bundler config. This works in plugin mode and in `nitro build` with the `vite` builder. Nitro warns when a plugin with a `nitro` key is added from another plugin's `config` hook, because Vite ignores it there.

## 4. Source maps and debug IDs

Detail: [research 04][r04], [research 07][r07], [research 14][r14], [research 09 F4, F5][r09], [research 05 F11 to F13][r05].

### Defaults and options

| Item | v3 (`nitro`) | v2 (`nitropack`) |
| --- | --- | --- |
| Option key | `sourcemap`, typed `boolean` | `sourceMap: boolean \| "inline" \| "hidden"` |
| Build default | `false` | `true` |
| Dev default | `true` (`nitro-dev` preset) | `true` |
| `"hidden"` | Passes through to the bundler, outside the public type. Probe: 0 `sourceMappingURL` comments. | Valid |
| `sourcesContent` | Deleted by `nitro:sourcemap` | Excluded by rollup (`sourcemapExcludeSources: true`) |
| `x_google_ignoreList` | Deleted | Kept |
| Maps with only `node_modules` sources | `mappings: ""` | `mappings: ""` |
| Virtual sources | `virtual:#nitro/virtual/*` | Raw id. Nuxt shows `../virtual:nuxt:...` paths that are not files. |
| Reads the other major's key | No. `sourceMap` does nothing on v3. | n/a |

Each `.map` file sits next to its chunk in `output.serverDir`. `sources` are relative to the `.map` file, so they stop pointing at files when `.output` moves. With `sourcemap: true`, every chunk has a `//# sourceMappingURL` comment. No Nitro path writes server maps into the public dir. In one edge case, a user root `build.outDir` becomes a public asset dir, and Nitro copies all its files into `output.publicDir` (code, unverified).

### `sourcesContent` with `experimental.sourcemapMinify: false`

| Builder | Result | Fix point |
| --- | --- | --- |
| CLI `rolldown` | Content kept | none needed |
| CLI `rollup` | Content missing. Nitro always sets `sourcemapExcludeSources: true`. | user `rollupConfig` or `build:config` |
| `vite` with Vite 8 (rolldown) | Content kept | none needed |
| `vite` with Vite 7 (rollup) | Content missing, also with `rollupConfig.output.sourcemapExcludeSources: false` | only `build:config` |

The probes confirm all four rows. With Vite 7, one map (`_libs/crossws.mjs.map`, `sources: []`) stays empty even with `sourcemapMinify: false`.

### What resolves in the probes

With server maps on, the throw site maps to the original file and line in every standalone variant: v3 CLI, Vite 8, Vite 7, v2, all three presets, `"hidden"`, minify. Exceptions and details:

| Stack | Final server maps | Note |
| --- | --- | --- |
| v3 standalone, all builders | Correct | `_libs/*` frames stay unmapped (empty `mappings`) |
| Nuxt 4 + Nitro 2, Nuxt 4 + Nitro 3, Nuxt 5 | Correct to `app/` and `server/` | 4 to 6 sources still point at unmapped intermediate style or entry files |
| TanStack Start + Nitro 3 | Correct | `sources` keep `?tss-serverfn-split` and `?tsr-split=component` |
| SolidStart 1 | Stop at `.vinxi/build/*.js` | Nitro 2 reads no input maps, and nothing joins them |
| SolidStart 2 + Nitro 3, `sourcemap: true` | Wrong line or no mapping | Cause in section 7. `sources` keep `?pick=GET&lang.ts` |
| v2 `cloudflare-module` after Wrangler | Wrangler's own map chains to the sources | The deployed file is Wrangler's `index.js`, not the Nitro chunks |

Query ids in `sources` stay in the symbolicated file name. Upload tools that read files from disk must strip the query and skip `virtual:` entries.

Client maps never contain server chunks. But client maps of TanStack Start and SolidStart 1 list server function files, and their `sourcesContent` holds the full server function body. Nitro copies client maps into the public dir and serves them. Deletion of client maps after the build is safe for the Nitro runtime, which treats a missing public file as absent.

### Debug IDs

- **Where to inject.** Inside the bundler run that writes `.output/server`. In plugin mode, that is the `nitro` environment. Nitro writes no server JS after that run. The `vercel` preset copies the server dir in `compiled`, so a later injection misses the copies.
- **Service builds give stale IDs.** A debug ID injected in the `ssr` service build loses its `//# debugId=` comment in the final chunk. The Sentry snippet survives, because it has side effects, and it registers the service ID. That ID points to the service map, which describes another file. With native debug IDs on the `nitro` environment too, the final chunk has a correct comment plus the stale snippet (probe, [research 14 claim 3][r14]).
- **Native `output.sourcemapDebugIds`.** Nitro does not set, block or override it. It reaches rolldown through `rolldownConfig` and the `nitro` environment, and rollup from 4.25.0. Nitro's map plugin keeps the `debugId` field. The `//# debugId=` comment survives minify (7 of 7 files). Native debug IDs give no runtime registry. The SDK reads `_sentryDebugIds`, so it still needs its snippet.
- **Content-based IDs.** Rolldown derives the debug ID from the file content. Two byte-identical chunks in two builds or two projects get the same ID.
- **Line 1 of `index.mjs`.** `nitro:server-main` prepends `globalThis.__nitro_main__ = import.meta.url;`. The probes show no column shift. The statement is on its own line, and the minifier runs after it.
- **Wrangler.** v3 with `no_bundle: true` keeps the files and the comments byte for byte. v2 Wrangler output has 0 `//# debugId=` comments (6 in the input).

### Upload points per mode

| Mode | Latest safe upload | Also sees final files |
| --- | --- | --- |
| CLI v3, `rolldown` or `rollup` | Nitro module `compiled` | `writeBundle` of a plugin in Nitro's bundler config, before the Vercel copies |
| `vite` builder (plugin mode, or CLI with Vite) | Vite `buildApp` `post` after `nitro()` | Nitro module `compiled`, `writeBundle` or `closeBundle` of the `nitro` environment |
| Nuxt 5 + Nitro 3 | Nuxt `close` | Nitro `compiled`. Not Nitro `close`: its first call comes before `compiled`. |
| Nuxt 4 (both Nitro majors), Nuxt 5 + Nitro 2 | Nitro `close` or Nuxt `close` | Nitro `compiled`, `writeBundle` |
| v2 CLI | Nitro `close` | `compiled`, `writeBundle` |

One choice works in all four Nuxt variants: inject in a plugin in `nitroConfig.rollupConfig.plugins` no later than `writeBundle`, and upload in Nuxt `close` or Nitro `compiled` (probe, [research 23][r23]). Never upload in Nuxt `build:done`. In three of four Nuxt variants it runs before Nitro starts.

A glob over `.output/server/**` also finds traced third-party files in `node_modules/`. They carry no bundler debug IDs, and nf3 does not copy their `.map` files. Some keep a `sourceMappingURL` comment to a missing file (code, unverified).

### Hard requirement: delete what the SDK turned on, and leak nothing

The map sets this rule for each source map flow (user, 2026-12-18): the SDK must still delete the source maps that it turned on, and no flow may leak source maps. The research files give these facts for it:

- Server maps never land in the public dir by default. Client maps do, and Nitro serves them until something deletes them.
- The `vercel` preset copies `__server.func` in its `compiled` hook, before module `compiled` hooks run. A deletion in a module `compiled` hook or later misses the copies, which ship their maps. A deletion in the bundler run (`writeBundle` or earlier) covers them ([research 07 F4][r07]).
- A deletion step in the `ssr` service build removes the service maps before `nitro:service-sourcemap` reads them. The final maps then stop at the service file (probe, I7 in [research 17][r17]).
- With Nitro 3, Nuxt turns `sourcemap.server: 'hidden'` into `true`, so the shipped files keep a `sourceMappingURL` comment (probe). After the SDK deletes the maps, the comment points to a missing file (code, I11).
- The prerender bundle writes maps into `node_modules/.nitro/prerender/`. They never reach `.output`.
- Vercel `excludeFiles` can remove `**/*.map` from function dirs, after any bundler-time upload.

## 5. Dependencies and server init order

Detail: [research 05][r05], [research 08][r08], [research 21][r21], [research 22][r22], [research 25][r25].

### Bundled vs external

| Build | Dependencies | Traced into `serverDir/node_modules` |
| --- | --- | --- |
| v3 `node-server`, `vercel` | Bundled into `_libs/*`, except native and non-bundleable packages from nf3 and the user's `traceDeps` | Only the external few, plus their dependency trees |
| v3 `cloudflare-module` | All bundled (`node: false`, `noExternals: true`) | None |
| v3 dev, prerender | External with absolute `file://` ids, not traced | None |
| v2 `node-server`, `vercel` | External, except `externals.inline` and 23 Nitro runtime dependencies | All of them, with `@vercel/nft` |
| v2 `cloudflare-module` | All bundled | None |

- The nf3 list that Nitro bundles into its dist holds `@sentry/tanstackstart-react`, `@sentry/profiling-node`, `import-in-the-middle` and `require-in-the-middle`. It does not hold `@sentry/node` or OpenTelemetry. nf3 removed `@sentry/node`, `@sentry/nuxt` and `@opentelemetry/instrumentation` in PR #23. Only a new Nitro release changes the list.
- `traceDeps: ['pg']` keeps a library external. `noExternals: ['pg']` keeps it bundled. `!pkg` removes a built-in entry. In v2 the options are `externals.inline`, `externals.external` and `externals.traceInclude`.
- An external package brings its whole dependency tree as real files. The TanStack Start server output has two copies of `@sentry/core` (probe, I31).

| Build | Library such as `pg` | OTel runtime hooks | Build-time orchestrion transform |
| --- | --- | --- | --- |
| v3 `node-server`, `vercel`, default | bundled | cannot patch | can patch |
| v3, library in `traceDeps` | external, traced | can patch | cannot patch |
| v3 dev, prerender | external | can patch | no bundle |
| v3 and v2 `cloudflare-module` | bundled | not applicable | can patch |
| v2 `node-server`, `vercel`, default | external, traced | can patch | only if in `externals.inline` |

This table describes design behavior. No probe ran OTel or orchestrion. A library that publishes to `diagnostics_channel` by itself works in all rows.

### Evaluation order in the v3 output

Probe result for `node-server`, CLI mode and Vite 8 plugin mode ([research 21][r21]):

1. `_libs/*` chunks with ESM code, in first-import order. Nitro's `fast-response` polyfill puts `_libs/h3+rou3+srvx.mjs` first.
2. Externals, in import order.
3. Entry chunk modules: `polyfills` modules, then global middleware with the bundled CommonJS packages it imports, then runtime plugin modules.
4. Runtime plugin functions in `useNitroApp()`, then the server listens.
5. Lazy routes and the Vite `ssr` service, on the first request that needs them.

Bundled CommonJS packages run lazily in a `require_*()` wrapper, so they run after a `polyfills` init. Node links every static import before any module body runs. So an init inside the static graph can hook CommonJS externals through `Module._load`, but its ESM resolve hook never sees ESM externals.

### Init methods

| Method | Before bundled ESM libs | `Module._load` sees CJS externals | Resolve hook sees ESM externals | Probed on |
| --- | --- | --- | --- | --- |
| Runtime plugin module | no | no | no | Node |
| `polyfills` app file, or a static entry wrapper | no | no | no | Node, local workerd |
| `polyfills` + `strictExecutionOrder` | yes | no | no | Node, about 9% larger output |
| Package init module in `polyfills` | yes, except the h3 chunk | yes | no | Node |
| Banner import of a file outside the bundle | yes | yes | no | Node, CLI mode only |
| Dynamic entry wrapper (`await import()`) | yes | yes | yes | Node, Vercel, local workerd |
| `node --import` | yes | yes | yes | Node (`node-server`), Vercel through `NODE_OPTIONS` |

- **Dynamic entry wrapper.** A module sets `nitro.options.entry` in `build:before` to a file that imports init and then runs `await import()` of the original entry. A module's `build:before` sees the final preset entry. The wrapper works in CLI mode and plugin mode, with and without minify.
- **Vercel.** `NODE_OPTIONS=--import ./init.mjs` works from a project env var and from `vercel.functions.environment` in `.vc-config.json`. The preload runs before the launcher. The launcher passes `--no-experimental-require-module`, so `require()` of ESM fails there. The dynamic wrapper also works (probe deploy, [research 22][r22]).
- **workerd.** The wrapper must re-export every named Worker export by name, for example `export const $DurableObject = mod.$DurableObject`. With `default` only, Rolldown drops `$DurableObject`, and a Worker with that binding does not start. The top-level `await` must settle in one microtask drain. A timer, `fetch()` or other I/O before the `import()` stops the Worker at startup. workerd has no ESM loader hooks (local workerd only, [research 25][r25]).
- **`--import` in v3** loads its own copy of the SDK from the project `node_modules`, because v3 bundles the SDK into `_libs` (inferred, not probed with the real SDK).
- **Middleware runs before plugin modules in v3.** `Sentry.init` in a Nitro plugin module runs after global middleware, the error handler and every module they import.

> **v2 delta.** Preset entries start with `import "#nitro-internal-pollyfills"`, filled from `unenv.polyfill`. v2 tree-shakes side-effect-only modules outside `moduleSideEffects`, so an init in that slot disappears without that option (probe). With it, init still runs after all external packages. A package init module plus `moduleSideEffects` runs first and sees CommonJS packages. `--import` and a dynamic wrapper through `rollup:before` see everything. In v2 the plugin module runs before the middleware module. Detail: [research 21 F13][r21], [research 08 F12][r08].

## 6. Presets in scope

Detail: [research 06][r06], [research 22][r22], [research 04 F13, F14][r04].

No preset moves, renames or rewrites a server chunk after the bundler writes it. Post-steps run in `compiled` and add files.

- **`node-server`.** No post-step. The files on disk are the files that run. The entry is `server/index.mjs`, and the user writes the start command, so `node --import` is possible.
- **`vercel`.** `compiled` writes `.vercel/output/config.json` and `__server.func/.vc-config.json` (`handler: "index.mjs"`, `launcherType: "Nodejs"`). With `sourcemap` truthy, it writes `shouldAddSourcemapSupport: true`. For ISR routes, observability routes and scheduled tasks it creates extra `.func` dirs. They are junction symlinks, or full byte copies (maps included) when a `functionRules` match or the cron function needs its own config. `excludeFiles` then deletes matching files.
- **`vercel` runtime.** `shouldAddSourcemapSupport: true` makes the launcher add `--enable-source-maps`. `Error.stack` then has frames such as `innerMake (/server/utils/thrower.ts:11:10)`. That path is absolute and exists nowhere. Node builds it from the relative `sources`. Library frames stay generated, because `_libs` maps are empty. `vercel.functions.shouldAddSourcemapSupport: false` turns the flag off and keeps the `.map` files (build checked, not deployed). With `"hidden"` the flag is still `true`, but no file has a `sourceMappingURL` comment (build probe in [research 17a A13][r17a]).
- **`cloudflare-module`.** A `renderChunk` plugin (`order: "post"`) rewrites `node:*` imports and `import.meta.url` calls inside the bundle, with a chained map. `compiled` writes `server/wrangler.json` with `no_bundle: true` and an `ESModule` rule for `**/*.mjs` and `**/*.js`, plus a redirect file in `<rootDir>/.wrangler/deploy/`. `wrangler deploy` from the project root then uses the generated config, not the user's `wrangler.toml`. The CI must keep the redirect file, which is outside `.output`. Wrangler uploads the files unchanged. It finds maps through `sourceMappingURL` and skips trailing `//# debugId=` comments. Nitro never sets `upload_source_maps`.

| Step | Preset | Changes JS or maps | Risk |
| --- | --- | --- | --- |
| `renderChunk` output rewrites | `cloudflare-module` (v3) | yes, inside the bundle, map chained | low |
| Wrangler upload with `no_bundle: true` | `cloudflare-module` (v3 default) | no | none |
| Wrangler esbuild bundle | `cloudflare-module` (v2 default, v3 with `no_bundle: false`) | yes, after Nitro | high |
| `shouldAddSourcemapSupport` | `vercel` (v3, visible maps) | no, runtime only | frames arrive pre-mapped (probe) |
| `.func` copies and symlinks | `vercel` (v3) | no, duplicates | duplicate uploads, missed steps after `compiled` |
| `excludeFiles` | `vercel` (v3) | deletes files | late uploads miss maps |

> **v2 delta.** `vercel` writes `functions/__fallback.func`, never sets `shouldAddSourcemapSupport`, and only makes symlinks. `cloudflare-module` inherits `minify: true`, has no output rewrite plugin, and writes no `no_bundle`. v2 writes `wrangler.json` only with `deployConfig` or on Workers Builds. In both cases `wrangler deploy` bundles `index.mjs` again with esbuild, unless the user config sets `no_bundle`. Probe: Wrangler's `index.js` maps to the original sources through Nitro's maps, with `sourcesContent` and an absolute `sourceRoot`, but it has no `//# debugId=` comment and no map `debugId`. Upload the Wrangler output, not `.output/server`. Detail: [research 06 F13, F14][r06], [research 14 claim 6][r14].

## 7. Host framework handoffs

Detail: [research 10][r10], [research 11][r11], [research 23][r23], [research 24][r24], `HOST-PROBES-SUMMARY.md`.

| Stack | Nitro | Integration mode | Final server bundler | Double bundling |
| --- | --- | --- | --- | --- |
| Nuxt 4.7.1 default | nitropack 2 | Embedded, Nitro builds in Nuxt `build:done` | Nitro rollup | Vite SSR output in `.nuxt/dist/server`, then Nitro |
| Nuxt 4.7.1 with `nitro` installed | nitro 3 (`@nuxt/nitro-v3-server`) | Embedded | Nitro rolldown | same |
| Nuxt 5.0.0-alpha.0 default | nitro 3 | Plugin mode, host-owned instance | Vite `nitro` environment | `ssr` service, then `nitro` |
| Nuxt 5.0.0-alpha.0 with `nitropack` | nitropack 2 (`@nuxt/nitropack-server`) | Embedded (`serverBuild: "separate"`) | Nitro rollup | as Nuxt 4 |
| SolidStart 1.5.1 | nitropack 2 through vinxi 0.5.11 | Embedded, in the parent process | Nitro rollup | `.vinxi/build/<router>`, then Nitro |
| SolidStart 2.2.5 | optional, `nitro()` after `solidStart()` | Plugin mode | Vite `nitro` environment | `ssr` service, then `nitro` |
| TanStack Start 1.170.1 | optional, `nitro()` after `tanstackStart()` | Plugin mode | Vite `nitro` environment | `ssr` service, then `nitro` |

### Nuxt 4 and Nuxt 5

- Nuxt picks the Nitro major from the project dependencies (`nitro` or `nitropack`), not from its own major. Read `nuxt.options._nitroMajor` (Nuxt 4) or `nuxt._serverBuilder.meta` (Nuxt 5, available in module setup).
- `sourcemap.server` maps onto Nitro differently per major. nitropack 2 gets `'hidden'` unchanged. Nitro 3 gets `!!server`, so `'hidden'` becomes `true` and the final files keep `sourceMappingURL` (probe: 26 of 26 files in Nuxt 4 + Nitro 3, 28 of 28 in Nuxt 5). In Nuxt 5 plugin mode, Nuxt also sets the top-level Vite `build.sourcemap` from `server`.
- Map chain. Nuxt 4 adds `nuxt:sourcemap-import`, a `load` hook in Nitro's `rollupConfig` that joins the Vite SSR maps. Nuxt 5 separate mode uses `nuxt:ssr-sourcemap`. Nuxt 5 plugin mode uses Nitro's `nitro:service-sourcemap`. All Nuxt probes map to `app/` and `server/`.
- Hook reach (probe, `node-server` only):

| Hook | Nuxt 5 + Nitro 3 | Nuxt 5 + Nitro 2, Nuxt 4 + Nitro 2 or 3 |
| --- | --- | --- |
| Plugin in `nitroConfig.rollupConfig.plugins`, `writeBundle` | final files | final files |
| Same plugin, `closeBundle` | final files | never runs |
| Nitro `close` | runs two times, the first before `compiled` | runs once, last |
| Nitro `compiled` | final files, `nitro.json` absent | final files |
| Nuxt `build:done` | final files | runs before Nitro starts |
| Nuxt `close` | final files | final files |
| `addVitePlugin` plugin in the `nitro` environment | never runs | n/a |

`addVitePlugin` limits its plugin to `client`, `ssr` and `nuxt._appServerEnvironments`. A plugin that a module pushes to `nuxt.options.vite.plugins` without `applyToEnvironment` reaches `nitro`. In Nuxt 5 plugin mode, the `nuxt:build-outputs` plugin replaces sentinel strings in the `ssr` chunks in a `generateBundle` with `order: 'post'`, so earlier `ssr` work on chunk content can go stale.

`@nuxt/vite-server` (`server.builder: 'vite'`) uses no Nitro and is out of scope.

### SolidStart 1 (vinxi)

vinxi builds each router (`client`, `ssr`, `server-fns`) in its own child process with Vite, then builds Nitro v2 in the parent process. Vite plugin state does not survive between these processes, and the Nitro step loads no user Vite plugin. vinxi minifies server routers and turns on no Vite source maps. Nitro v2 reads no input maps. So the final maps stop at `.vinxi/build/*.js`, also when the user turns on Vite maps (probe). vinxi deletes `.js` files and their maps from the public `assets` folder of server routers. The final server bundle is reachable only from a Nitro module in `server.modules` (`rollup:before`, `compiled`).

### SolidStart 2 and TanStack Start

Both are Vite plugin arrays with `client` and `ssr` environments and `builder.sharedPlugins: true`. Neither depends on Nitro. With `nitro()` they use the generic plugin-mode handoff. Nitro turns the host's `ssr` environment into a service with its own `outDir` and `sourcemap`. A Vite plugin with `applyToEnvironment` for `nitro` sees the final server bundle in `generateBundle` and `writeBundle`. TanStack Start runs its prerender and sitemap step in a `buildApp` `post` hook with `enforce: "post"`, after Nitro's build.

Server function compilers and route-splitting transforms put query ids into `sources`: TanStack Start `?tss-serverfn-split` and `?tsr-split=component`, SolidStart 1 `?tsr-directive-use-server=` and `?pick=`, SolidStart 2 `?pick=GET&lang.ts`. A TanStack server function frame can show the generated name `<var>_createServerFn_handler` and the wrapper `__executeServer`.

### The SolidStart 2 map chain break

With Nitro `sourcemap: true`, final SolidStart 2 server maps are wrong. The service maps are correct. The chain breaks in the `nitro` environment ([research 24][r24]):

1. SolidStart passes `.js` in the `extensions` of `vite-plugin-solid` and adds the plugin without `applyToEnvironment`. So the `solid` plugin also transforms the service files `node_modules/.nitro/vite/services/ssr/*.js` in the `nitro` environment.
2. `vite-plugin-solid` 2.11.17 calls Babel without `inputSourceMap: false`. Babel follows the `//# sourceMappingURL` comment of the service file, reads the service map from disk, and returns a map that already points to `src/`.
3. `nitro:service-sourcemap` gave rolldown the same service map in `load`. Rolldown treats the transform map as a map to the previous step and applies the service map a second time.
4. Result: `boom.ts:1:0` instead of `2:8`, and `ssr.mjs` frames land in `node_modules` code. Only `node_modules` sources remain, so `sourcemapMinify` empties the `ssr.mjs` map.

Tested workarounds, each with correct frames: `solidStart({ solid: { babel: { inputSourceMap: false } } })`, `solidStart({ solid: { exclude: [/\/vite\/services\//] } })`, or a plugin on the `nitro` environment with `transform: { order: 'pre' }` that strips the `sourceMappingURL` line from service files. `enforce: 'pre'` alone runs too late. With `'hidden'`, the service files have no comment, and the SDK default avoids the break (probe in [research 17c][r17c]). TanStack Start is not affected, because no plugin transforms its service files in the `nitro` environment. Upstream fix candidates: `inputSourceMap: false` in `vite-plugin-solid`, a stripped comment in `nitro:service-sourcemap`, or a `solid` plugin limited to `client` and `ssr`.

## 8. Dev mode and prerender

Detail: [research 15][r15], [research 16][r16].

### Dev mode

| | v3 `nitro dev` | v3 `vite dev` (plugin mode) | v2 `nitropack dev` |
| --- | --- | --- | --- |
| What runs | One rolldown bundle, `node_modules/.nitro/dev/index.mjs` with map | Source modules through a Vite `ModuleRunner` | One rollup bundle, `.nitro/dev/index.mjs` |
| Where | env-runner `node-worker` worker thread | env-runner worker in the Vite process | `Worker` in the CLI process |
| `error.stack` in the `error` hook | Bundle frames | Original frames, mapped by Vite's `Error.prepareStackTrace` | Bundle frames |
| `in_app` from the Node parser | `false` for every app frame, because the path has `node_modules/` | `true` | `true`, the path is outside `node_modules` |

- `NODE_OPTIONS=--enable-source-maps` reaches the dev worker and maps the frames in both CLI dev setups. Nitro never sets the flag.
- Both dev error handlers overwrite `error.stack` after the `error` hook with a mapped string. The v3 string has no `Error:` header. The v2 frames have no indent.
- Plugin-mode dev writes no bundle. `renderChunk`, `generateBundle`, `writeBundle` and `compiled` never fire. Dev maps are not an upload target.

### Prerender

- When at least one route prerenders, `prerender()` calls `createNitro` again with the `nitro-prerender` preset. That instance bundles the whole app into `node_modules/.nitro/prerender/` (v2: `.nitro/prerender/`) and runs it to fetch each route.
- App code runs at build time. Every Nitro plugin runs, and a Sentry init in a plugin or in an `ssr` service runs too. v3 runs it in a worker thread, v2 in the main thread of the build process.
- The bundle is always a Node bundle with external untraced dependencies and no Vite plugins, also for `cloudflare-module` targets and in plugin mode. It uses the CLI builder, or rolldown in plugin mode. Without a resolvable rolldown, plugin mode prerenders with `builder: false` and runs the sources. Code that a Vite plugin injected into the `ssr` service still arrives, because the prerender bundle bundles the service output again.
- The code sees `import.meta.prerender === true` and `import.meta.preset === "nitro-prerender"`. v3 does not replace `process.env.NODE_ENV`. v2 replaces it with `"prerender"` in bundled code only.
- Module `setup` runs once per instance. `build:before`, `build:config`, `rollup:before` and `compiled` fire on the prerender instance. `close` does not. Config changes that a module makes on the parent's options do not reach the child. Use `prerender:config` or repeat the change per instance.
- In the prerender `compiled` hook, `output.dir` is the app's `.output`, and `.output/nitro.json` says `nitro-prerender`. Check the preset, not the paths.
- Prerender maps stay in `node_modules/.nitro/prerender/`. Only the pages reach `.output/public/`.

## 9. Ranked SDK implications

Source: [research 18][r18], built on the audit in [research 17][r17]. The user confirmed the ranking on 2026-12-17. 34 entries in four tiers. One entry is one fix with one "done" state. I7, I38, I12 and I13 are merged into other entries. None is dropped. Criteria in order: harm, reach, silence. Low confidence does not lower the rank.

### P0: fix first

| Entry | Title | Affected SDK |
| --- | --- | --- |
| [P0-1] | I32: `Sentry.init` runs during the Nitro prerender build | `sentryNitro()`, `sentryVitePlugin` Nitro module, `@sentry/tanstackstart-react`, maybe `@sentry/solidstart` |
| [P0-2] | I1: the Vite plugin injects debug IDs into the Nitro `ssr` service | `@sentry/solidstart` (SolidStart 2), `sentryVitePlugin`, `@sentry/bundler-plugins` |
| [P0-3] | I2: SolidStart 2, `@sentry/nitro` adds a second debug ID, and the old one wins | `@sentry/solidstart` |
| [P0-4] | I5: Nitro 2 on `cloudflare-module`, uploaded maps do not describe the deployed Worker | `@sentry/nuxt` (Nuxt 4 + nitropack 2) |
| [P0-5] | I24: `--import` init needs `node_modules` that `.output` does not ship | `@sentry/nitro` |

### P1

| Entry | Title | Affected SDK |
| --- | --- | --- |
| [P1-1] | I10: the "source maps not set" path never runs | `@sentry/nuxt` |
| [P1-2] | I28: no build-time instrumentation with the `vite` builder | `@sentry/nitro` |
| [P1-3] | I17: on Vercel, visible server maps turn on runtime remapping | all Nitro SDKs, by default `@sentry/nuxt` |
| [P1-4] | I6: `nitro.options.sourcemap` stays unset, so SSR maps stop at the service file | `sentryVitePlugin` (`server-utils`) |
| [P1-5] | I29: bundled runtime channel injection warns on every start on Node before 24.13 | `@sentry/nitro`, `sentryNitro()` |
| [P1-6] | I18: server maps are deleted after a failed upload | `@sentry/nitro`, `@sentry/solidstart` (SolidStart 2) |
| [P1-7] | I21: `release.inject`, `bundleSizeOptimizations` and `moduleMetadata` do nothing | `@sentry/nitro`, `@sentry/solidstart` (SolidStart 2) |
| [P1-8] | I33: the Sentry Rollup plugin also uploads the prerender bundle | `@sentry/nuxt` |
| [P1-9] | I30: orchestrion is skipped when Nitro gets a Cloudflare preset from the environment | `@sentry/nuxt` |
| [P1-10] | I23: server init in a runtime plugin runs after libraries, externals and middleware | `sentryNitro()`, `@sentry/nuxt`, `@sentry/solidstart`, `@sentry/tanstackstart-react` |
| [P1-11] | I25: deprecated `experimental_dynamic-import` drops the entry exports on Nitro 3 | `@sentry/nuxt` |
| [P1-12] | I35: kept client maps publish server function source | `@sentry/tanstackstart-react`, `@sentry/solidstart` (SolidStart 1) |

### P2

| Entry | Title | Affected SDK |
| --- | --- | --- |
| [P2-1] | I4: SolidStart 1 debug IDs and uploads belong to `.vinxi/build` | `@sentry/solidstart` (SolidStart 1) |
| [P2-2] | I27: the Cloudflare Worker wrapper reads the entry before the preset replaces it | `@sentry/nuxt` (Nitro 3) |
| [P2-3] | I11: Nuxt on Nitro 3 reads and writes the wrong server source map settings | `@sentry/nuxt` |
| [P2-4] | I3: steps in Nitro `compiled` miss the Vercel `.func` copies | `@sentry/nitro`, `sentryNitro()`, `@sentry/nuxt` |
| [P2-5] | I14: the SDK ignores `sourcemap` in `nitro({...})` and `nitro.config.ts` | `@sentry/solidstart` (SolidStart 2) |
| [P2-6] | I9: Nitro `sourcemap: true` gives double-mapped server maps | `@sentry/solidstart` (SolidStart 2) |
| [P2-7] | I8: no service map join on Nitro before 3.0.261211-rc | `@sentry/solidstart`, `sentryVitePlugin` |
| [P2-8] | I16: no `sourcesContent` with the `rollup` builder and with Vite 7 | `@sentry/nitro`, `sentryNitro()`, `sentryVitePlugin` |
| [P2-9] | I36: no Sentry setup for Nitro on `cloudflare-module` (feature request) | `@sentry/nitro`, `sentryNitro()` |
| [P2-10] | I22: the deprecated `rollup:before` hook on Nitro 3 | `@sentry/nitro` |
| [P2-11] | I19: `sourcemaps.rewriteSources` has no effect in the Nitro modules | `@sentry/nitro`, `@sentry/solidstart`, `sentryNitro()` |
| [P2-12] | I20: the server upload scans traced `.output/server/node_modules` | `@sentry/nitro`, `sentryNitro()`, `@sentry/tanstackstart-react`, `@sentry/solidstart`, `@sentry/nuxt` |
| [P2-13] | I26: deprecated `top-level-import` edits `index.mjs` after the map upload | `@sentry/nuxt` |

### P3

| Entry | Title | Affected SDK |
| --- | --- | --- |
| [P3-1] | I37: no server setup without `nitro/vite` | `@sentry/solidstart` (SolidStart 2) |
| [P3-2] | I15: the user `sourcemap` lookup reads the internal `nitro.options._c12` | `@sentry/tanstackstart-react` |
| [P3-3] | I34: `nitro dev` errors have no in-app frames | `@sentry/nitro`, `sentryNitro()` |
| [P3-4] | I31: the server output has two copies of `@sentry/core` | `@sentry/tanstackstart-react` |

### Shared fixes

Input for the follow-up architecture effort. It decides nothing about where shared code lives.

- **Each SDK sets server source maps for its own setup.** No shared code knows the Nitro major, the builder, or where the user put the value: I6, I10, I11, I14, I15, I16, I17.
- **Debug ID injection runs in an intermediate build:** I1, I2, I4. TanStack Start already excludes the service (`isNitroService`).
- **Work in Nitro `compiled` or Nuxt `close` runs outside the bundler and after the preset copies:** I3, I18, I19, I20, I21, I26.
- **The prerender build is a second Nitro instance with the same modules:** I32, I33. `@sentry/nuxt` has the runtime guard.
- **Nitro 3 bundles `@sentry/*`, and runtime plugins run late:** I23, I24, I29, I31, I36. The dynamic entry wrapper is the proven way to run init first.
- **A fix exists in one package but not in its siblings:** I1 (`isNitroService`), I8 (service map join), I18 (upload-failure guard), I22 (`onNitroBundlerConfig`), I29 (`traceDeps`), I32 (prerender guard).

## 10. Open questions

### Not yet specified on the map

- **Monorepo and pnpm layouts.** Symlinked workspace packages can change nft tracing, the hoisted version that nf3 links, and `sources` paths.
- **User overrides.** `rollupConfig`, `rolldownConfig`, `vite.build` and `build:config` hooks can undo what a Sentry plugin sets. Known cases so far: a user `output.sourcemap` replaces Nitro's value, and Nuxt does not see `nitro.rolldownConfig` (I11).
- **Build determinism and release names.** v3 chunk names have no hash, and rolldown debug IDs come from content. Identical files share one ID across builds and projects. Does that matter for release or debug ID matching?
- **Dev mode in host frameworks.** Nuxt 4 + Nitro 3 and Nuxt 5 dev, and `cloudflare-module` dev with the miniflare runner. No host ran in dev.
- **Static generation.** `nuxt generate`, and whether SolidStart 2 and TanStack Start use Nitro's prerenderer. Do the hook order and the double module run change?

### Open checks from the audit

From [research 17, Open checks][r17checks]. Each needs a probe with the real SDK.

1. Which artifact does Sentry use when two uploads share one debug ID? (I1, I2)
2. Does debug ID lookup still match pre-mapped Vercel frames, and what does processing do with them? A real deploy is also needed for I3. (I17, I3)
3. Does the Sentry snippet survive the Nitro 2 Wrangler bundle, and which debug ID wins? (I5)
4. Does `sentry` CLI 0.50.0 skip `node_modules` in a folder upload, and what does it upload? (I20)
5. Does a `.output`-only deploy fail to start with `--import @sentry/nitro/import`? (I24)
6. Does the SolidStart 2 runtime init guard `nitro-prerender`? Does TanStack Start init run in a Nitro prerender build? (I32)
7. Do the plugins that `@sentry/nuxt` adds in `nitro:init` also reach the prerender child? (I33)
8. Does the orchestrion Vite plugin transform in the `ssr` service and in the `nitro` environment?
9. Part B items with code-read confidence need a build with the real `@sentry/nuxt`. (I25, I26, I30, I12, I27, I13)
10. `vercel` and `cloudflare-module` items for SolidStart and TanStack Start are code-read. (I3 for SolidStart 2, I17)
11. Does `process.setSourceMapsEnabled(true)` in the `nitro dev` worker give in-app frames? Node docs say it affects only modules loaded later. (I34)
12. SolidStart 2 without `nitro/vite` was not built. (I37)

### Other unverified claims

- The `compiled` order preset, then user config, then modules rests on a code comment. No probe checked it with a preset that has hooks ([research 01 F8][r01], [research 07 F3][r07]).
- The Vercel `.func` copies and their debug IDs were never built with Nuxt ([research 23 limits][r23]).
- `vercel.functions.shouldAddSourcemapSupport: false` was built but not deployed. The `'hidden'` case on Vercel was built but not deployed.
- Rolldown and rollup probably do not read input maps of `node_modules` files, so bundled `@sentry/node` frames map to its published JS ([research 05 F12][r05]).
- Production workerd and the 1-second startup limit were not tested with the wrapper ([research 25][r25]).
- Inline `nitro({...})` options under `nitro build` were not probed ([research 02 F2][r02]).

## 11. Where research files disagree

Later probes settle each case below. This reference follows the later file.

| Earlier claim | Later result |
| --- | --- |
| [Research 04 F12][r04] and [01][r01]: `nitro:server-main` can shift line 1 of `index.mjs` by about 45 columns. | [Research 14 claim 2][r14]: refuted. The statement is on its own line, and the map is correct with and without minify. |
| [Research 04 F13][r04] and [06 F4][r06]: how the Vercel launcher remaps stacks is unknown, maybe `source-map-support`. | [Research 22 F1][r22]: the launcher adds `--enable-source-maps`. No `source-map-support` is active. |
| [Research 09 F4][r09]: unverified whether v3 passes `"hidden"` to the bundler. | [Research 04 F2][r04] (code) and the standalone probe `node-server-sourcemap-hidden` (0 comments): it passes through. |
| [Research 08 F7, F10][r08] and [21 F6][r21]: top-level `await` on workerd and Vercel, and `NODE_OPTIONS=--import` on Vercel, are unverified. | [Research 22][r22] and [25][r25]: all three work. workerd adds the named re-export and one-drain rules. |
| [Research 10][r10], open question: Nitro adds Nuxt's `rollupConfig.plugins` to the `nitro` environment only in dev. | [Research 23 F1][r23]: they run in the production `nitro` environment too. |
| [Research 11 A5][r11] and [09][r09]: Nitro v2 reads no input maps, so v2 host maps stop at intermediate code. | [Research 14 claim 4][r14]: true for SolidStart 1. Nuxt 4 + Nitro 2 maps resolve, because Nuxt adds its own join plugin ([research 10 F5][r10]). |
| [Research 14 F10][r14]: cause of the SolidStart 2 break unknown. Candidate: a plugin that transforms service files again. | [Research 24][r24]: confirmed. The plugin is `vite-plugin-solid`. |
| [Research 18][r18], round 2 log: I1 is "P0 #1". | [Research 18][r18], round 6 final order: I32 is first and I1 second. The final order is the one in section 9. |

Two sources outside the repo also disagree. Wrangler docs say that maps upload by default from Wrangler 4.150.0. Wrangler `main` uploads them by default only when Workers Observability is on ([research 06 F12][r06]). No probe pinned this.

[r01]: research/01-nitro-v3-build-pipeline.md
[r02]: research/02-integration-modes.md
[r03]: research/03-vite-environment-api.md
[r04]: research/04-source-map-output.md
[r05]: research/05-externals-and-tracing.md
[r06]: research/06-preset-post-bundle-steps.md
[r07]: research/07-debug-id-and-upload-points.md
[r08]: research/08-server-init-injection.md
[r09]: research/09-nitro-v2-deltas.md
[r10]: research/10-nuxt-handoff.md
[r11]: research/11-solidstart-tanstack-handoff.md
[r14]: research/14-probe-source-map-analysis.md
[r15]: research/15-dev-mode.md
[r16]: research/16-prerender.md
[r17]: research/17-sdk-audit.md
[r17checks]: research/17-sdk-audit.md#open-checks
[r17a]: research/17a-audit-nitro-bundler-plugins.md#a13-nitro-on-vercel-a-user-sourcemap-true-gives-pre-mapped-frames
[r17c]: research/17c-audit-solidstart-tanstack.md#c7-solidstart-2-sourcemap-true-gives-double-mapped-server-maps-vite-plugin-solid
[r18]: research/18-ranked-implications.md
[r21]: research/21-execution-order.md
[r22]: research/22-vercel-runtime-remap.md
[r23]: research/23-nuxt5-hook-reach.md
[r24]: research/24-solidstart2-map-chain.md
[r25]: research/25-wrapper-on-workerd.md

[P0-1]: research/18-ranked-implications.md#p0-1-i32-sentryinit-runs-during-the-nitro-prerender-build
[P0-2]: research/18-ranked-implications.md#p0-2-i1-merges-i7-the-vite-plugin-injects-debug-ids-into-the-nitro-ssr-service-and-final-server-chunks-keep-them
[P0-3]: research/18-ranked-implications.md#p0-3-i2-merges-i38-solidstart-2-sentrynitro-adds-a-second-debug-id-and-the-old-one-wins-at-runtime
[P0-4]: research/18-ranked-implications.md#p0-4-i5-nitro-2-on-cloudflare-module-uploaded-maps-do-not-describe-the-worker-that-wrangler-deploys
[P0-5]: research/18-ranked-implications.md#p0-5-i24-sentrynitro---import-init-needs-node_modules-that-output-does-not-ship
[P1-1]: research/18-ranked-implications.md#p1-1-i10-nuxt-the-source-maps-not-set-path-never-runs
[P1-2]: research/18-ranked-implications.md#p1-2-i28-sentrynitro-adds-no-build-time-instrumentation-with-the-vite-builder
[P1-3]: research/18-ranked-implications.md#p1-3-i17-on-vercel-visible-server-maps-turn-on-runtime-remapping-so-frames-arrive-pre-mapped
[P1-4]: research/18-ranked-implications.md#p1-4-i6-sentryviteplugin-leaves-nitrooptionssourcemap-unset-so-ssr-maps-stop-at-the-vite-service-file
[P1-5]: research/18-ranked-implications.md#p1-5-i29-bundled-runtime-channel-injection-warns-on-every-start-on-node-older-than-2413
[P1-6]: research/18-ranked-implications.md#p1-6-i18-sentrynitro-deletes-server-maps-when-the-upload-failed
[P1-7]: research/18-ranked-implications.md#p1-7-i21-sentrynitro-ignores-releaseinject-bundlesizeoptimizations-and-modulemetadata
[P1-8]: research/18-ranked-implications.md#p1-8-i33-nuxt-the-sentry-rollup-plugin-also-uploads-the-prerender-bundle
[P1-9]: research/18-ranked-implications.md#p1-9-i30-nuxt-on-cloudflare-orchestrion-is-skipped-when-nitro-gets-the-preset-from-the-environment
[P1-10]: research/18-ranked-implications.md#p1-10-i23-server-init-in-a-nitro-runtime-plugin-runs-after-bundled-libraries-externals-and-global-middleware
[P1-11]: research/18-ranked-implications.md#p1-11-i25-nuxt-deprecated-experimental_dynamic-import-drops-the-entry-exports-on-nitro-3
[P1-12]: research/18-ranked-implications.md#p1-12-i35-kept-client-maps-publish-server-function-source
[P2-1]: research/18-ranked-implications.md#p2-1-i4-solidstart-1-server-debug-ids-and-uploads-belong-to-vinxibuild-not-to-the-final-nitro-output
[P2-2]: research/18-ranked-implications.md#p2-2-i27-nuxt--nitro-3-on-cloudflare-the-worker-wrapper-reads-the-entry-before-the-preset-replaces-it
[P2-3]: research/18-ranked-implications.md#p2-3-i11-merges-i12-i13-nuxt-on-nitro-3-reads-and-writes-the-wrong-server-source-map-settings
[P2-4]: research/18-ranked-implications.md#p2-4-i3-steps-in-nitro-compiled-miss-the-vercel-func-copies
[P2-5]: research/18-ranked-implications.md#p2-5-i14-solidstart-2-the-sdk-ignores-sourcemap-in-nitro-and-nitroconfigts
[P2-6]: research/18-ranked-implications.md#p2-6-i9-solidstart-2-nitro-sourcemap-true-gives-double-mapped-server-maps
[P2-7]: research/18-ranked-implications.md#p2-7-i8-no-service-map-join-on-nitro-older-than-30261211-rc
[P2-8]: research/18-ranked-implications.md#p2-8-i16-no-sourcescontent-with-the-rollup-builder-and-with-vite-7
[P2-9]: research/18-ranked-implications.md#p2-9-i36-no-sentry-setup-for-nitro-on-cloudflare-module-feature-request
[P2-10]: research/18-ranked-implications.md#p2-10-i22-sentrynitro-uses-the-deprecated-rollupbefore-hook-on-nitro-3
[P2-11]: research/18-ranked-implications.md#p2-11-i19-sourcemapsrewritesources-has-no-effect-in-the-nitro-modules
[P2-12]: research/18-ranked-implications.md#p2-12-i20-the-server-upload-scans-traced-outputservernode_modules
[P2-13]: research/18-ranked-implications.md#p2-13-i26-nuxt-deprecated-top-level-import-edits-indexmjs-after-the-map-upload
[P3-1]: research/18-ranked-implications.md#p3-1-i37-solidstart-2-no-server-setup-without-nitrovite
[P3-2]: research/18-ranked-implications.md#p3-2-i15-tanstack-start-reads-the-internal-nitrooptions_c12
[P3-3]: research/18-ranked-implications.md#p3-3-i34-nitro-dev-errors-have-no-in-app-frames
[P3-4]: research/18-ranked-implications.md#p3-4-i31-tanstack-start-the-server-output-has-two-copies-of-sentrycore
