# 10: How Nuxt 4 and Nuxt 5 alpha hand their build to Nitro

Ticket: [10-nuxt-handoff](../issues/10-nuxt-handoff.md). Researched 2026-12-17 from published packages only. Nothing was built or run.

Short paths below start at `~/Documents/DEV/nitro-probes/_sources/npm/` (abbreviated `npm/`). New packs for this ticket: `_nuxt_kit_*`, `_nuxt_schema_*`, `_nuxt_vite-server_*`, `_nuxt_nitro-v3-server_4.7.1`, `_nuxt_nitro-compat_5.0.0-alpha.0`.

## Answer

| | Nuxt 4.7.1 default | Nuxt 4.7.1 + `nitro` installed | Nuxt 5.0.0-alpha.0 default | Either, `server.builder: 'vite'` |
|---|---|---|---|---|
| Server builder package | `@nuxt/nitro-server` | `@nuxt/nitro-v3-server` | `@nuxt/nitro-server` (Nitro v3) | `@nuxt/vite-server` |
| Nitro | nitropack 2 | nitro 3 | nitro 3 | none |
| Integration mode | embedded | embedded | plugin (`nitro/vite`) | no Nitro |
| Who bundles the final server | Nitro (rollup) | Nitro (rolldown by default) | Vite builder, `nitro` environment | Vite `ssr` environment |
| Double bundling | yes: Vite SSR output in `.nuxt/dist/server`, then Nitro | yes, same | yes, but inside Vite: `ssr` service, then `nitro` env | no |
| When the Nitro build runs | in Nuxt `build:done` | in Nuxt `build:done` | inside `builder.bundle()`, before `build:done` | n/a |

Nuxt 4.7.1 never uses the Nuxt 5 default column: it forces the Vite environment mode off (F2).

## Findings

### F1. Nuxt core picks a "server builder" package, and the Nitro major picks the package

- Claim: Nuxt 4.7.1 resolves `server.builder` to `@nuxt/nitro-server` by default (`nitro` maps to `@nuxt/nitro-server`, `vite` to `@nuxt/vite-server`). At load time, core swaps `@nuxt/nitro-server` for `@nuxt/nitro-v3-server` when `_nitroMajor === 3`. `_nitroMajor` is 3 when the project `package.json` declares `nitro`, 2 when it declares `nitropack`, and 2 when it declares neither.
- Evidence: `npm/_nuxt_schema_4.7.1/package/dist/index.mjs:1035-1045` (server builder default), `:1003-1017` (`detectNitroMajor`, default 2); `npm/nuxt_4.7.1/package/dist/index.mjs:1719-1723` (`resolveServerBuilderPackage`). Nuxt 4.7.1 depends on all three builder packages: `npm/nuxt_4.7.1/package/package.json` (`@nuxt/nitro-server`, `@nuxt/nitro-v3-server`, `@nuxt/vite-server`).
- Claim: Nuxt 5.0.0-alpha.0 inverts this. `@nuxt/nitro-server` now runs Nitro v3. A project that installs `nitropack` (and not `nitro`) gets `@nuxt/nitropack-server`, which Nuxt does not ship. `nitro` wins when both are installed. `nitro` and `nitropack` are optional peer dependencies of `nuxt` 5.
- Evidence: `npm/nuxt_5.0.0-alpha.0/package/dist/config.mjs:430-447` (`NITRO_RUNTIMES`), `:501-504`, `:638-642`; `npm/nuxt_5.0.0-alpha.0/package/package.json` (peer `nitro`, `nitropack`, both optional); `npm/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:2812-2824` (`meta.engine = { name: 'nitro', major: 3 }`). Docs: https://nuxt.com/docs/5.x/guide/concepts/server-engine ("`@nuxt/nitropack-server` runs Nitro v2 and is selected when a project installs `nitropack` instead of `nitro`").
- Sentry relevance: the SDK cannot infer the Nitro major from the Nuxt major. Nuxt 4.7.1 can run Nitro 3, and Nuxt 5 can run Nitro 2. Read `nuxt.options._nitroMajor` or the server builder meta, not the Nuxt version.

### F2. Nuxt 5 loads the server builder before modules; builders declare a `meta` contract

- Claim: Nuxt 5 calls `loadServerBuilder` at the start of `initNuxt`, before `installModules`. It reads the builder `meta` (`contract`, `serverApis`, `engine`, `serverBuild`). `serverBuild` is `"separate"`, `"either"` or `"environment"`. `resolveBuildsSeparately` returns false (Vite environment mode) when the app builder declares `meta.serverEnvironment === true` and the server builder is not `"separate"`. Nuxt then sets `experimental.nitroViteEnvironment = !buildsSeparately`. `@nuxt/vite-builder` 5 declares `serverEnvironment: true`. `@nuxt/nitro-server` 5 declares `serverBuild: "either"`. `@nuxt/vite-server` 5 declares `serverBuild: "environment"`.
- Evidence: `npm/nuxt_5.0.0-alpha.0/package/dist/index.mjs:14268-14272`, `:14334`, `:14376` (order); `:8453-8483` (`loadServerBuilder`); `:8511-8515` (`resolveBuildsSeparately`); `npm/_nuxt_kit_5.0.0-alpha.0/package/dist/plugins-DHQUAbEy.mjs:840-870` (`SERVER_BUILDER_CONTRACT = 1`, `resolveServerBuilderMeta`, `getNitroMajor`); `npm/_nuxt_vite-builder_5.0.0-alpha.0/package/dist/index.mjs:10`; `npm/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:2812-2824`; `npm/_nuxt_vite-server_5.0.0-alpha.0/package/dist/index.mjs:1479-1483`.
- Claim: Nuxt 4.7.1 has no `meta`. It loads the server builder after modules, in `bundleServer`. It forces `experimental.nitroViteEnvironment` to `false` (warning `NUXT_B5039`: "The server is built with Nitro's own bundler.").
- Evidence: `npm/nuxt_4.7.1/package/dist/index.mjs:1705-1717`, `:14335`, `:14374`; `npm/_nuxt_schema_4.7.1/package/dist/index.mjs:91-94`, `:956-959`.
- Sentry relevance: in Nuxt 5 a module can read `nuxt._serverBuilder.meta` during its own setup and choose its setup path (Nitro v3 env, Nitro v3 separate, Nitro v2, or no Nitro). In Nuxt 4.7.1 it cannot. It must use `_nitroMajor` and `server.builder`.

### F3. `resolveServerVariant` picks a runtime file per server API, not a build path

- Claim: `@nuxt/kit` 4.7.1 and 5.0.0-alpha.0 export `resolveServerVariant({ nitro2?, nitro3?, nuxt? })`. It returns the variant that the host server prefers. Kit 4.7.1 derives the host list from `server.builder` and the Nitro major (Nitro 3: `nitro3, nuxt, nitro2`; Nitro 2: `nitro2, nuxt`; a non-Nitro builder: `nuxt`). Kit 5 reads `meta.serverApis` first. `@nuxt/nitro-server` 5 lists `nitro3, nuxt, nitro2`; `@nuxt/vite-server` 5 lists only `nuxt`.
- Evidence: `npm/_nuxt_kit_4.7.1/package/dist/plugins-DRmQT6Eo.mjs:2960-3001` (`SERVER_APIS`, `getHostServerApis`, `resolveServerVariant`); `npm/_nuxt_kit_5.0.0-alpha.0/package/dist/plugins-DHQUAbEy.mjs:4780-4795`.
- Sentry relevance: this is the tool to pick a server plugin or handler file per runtime. It does not say where the final server bundle is, or which bundler builds it. A Sentry module still needs F4 to F7 for build-side work.

### F4. Nuxt 4.7.1 (and 5 in separate mode): embedded mode, Vite SSR output re-bundled by Nitro

- Claim: `@nuxt/vite-builder` builds the client to `.nuxt/dist/client` and the SSR bundle to `.nuxt/dist/server/server.mjs` (`ssr: true`, rolldown, `entryFileNames: '[name].mjs'`). It sets the `serverEntry` build output to `export { default } from "<buildDir>/dist/server/server.mjs"`. The Nitro server builder registers each build output as a Nitro virtual module (`nuxt/internal/entry`, `nuxt/internal/manifest`, ...). Nitro then bundles that file again. Nitro inlines it because `externals.inline` (v2) or `noExternals` (v3) holds `nuxt.options.buildDir`.
- Evidence: `npm/_nuxt_vite-builder_4.7.1/package/dist/index.mjs:2399-2425` (`ssrEnvironment`, `outDir: <buildDir>/dist/server`), `:2153-2160` (client `outDir: <buildDir>/dist/client`), `:3471-3480` (`ServerEntryPlugin`); `npm/_nuxt_kit_4.7.1/package/dist/internal/index.mjs:1355-1362` (`BUILD_OUTPUT_SPECIFIERS`), `:1481-1500` (`getServerRuntime`); `npm/_nuxt_nitro-server_4.7.1/package/dist/index.mjs:1881` (virtuals), `:1806-1814` (`externals.inline` with `buildDir`); `npm/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:3097-3100` (`noExternals`), `:2863` in vite-builder 5 (`ServerEntryPlugin`, `npm/_nuxt_vite-builder_5.0.0-alpha.0/package/dist/vite-DxqNZlVy.mjs:2858-2875`).
- Claim: Nitro builds in a Nuxt `build:done` hook that the server builder registers: `nitro:build:before`, `prepare`, `prerender`, `build(nitro)`. The client reaches `.output/public` through Nitro `publicAssets` (`<buildDir>/dist/client/<buildAssetsDir>`), copied in Nitro `rollup:before`.
- Evidence: `npm/_nuxt_nitro-server_4.7.1/package/dist/index.mjs:2354-2380`, `:1794-1798` (`publicAssets`), `:2306-2309` (`copyPublicAssets`); `npm/_nuxt_nitro-v3-server_4.7.1/package/dist/index.mjs:984-1010`; Nuxt 5 separate path: `npm/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:1091`, `:1138-1165`, `:3662-3663`.
- Sentry relevance: two bundlers touch every server file. Anything a Vite plugin does to SSR chunks (debug ID snippet, injected import) lands in `.nuxt/dist/server`, and Nitro then rewrites it. Debug IDs and map upload must target the Nitro output in `.output/server`, not the Vite SSR output. Vite SSR chunk names do not survive.

### F5. Server source maps are chained across the two bundlers by a load hook

- Claim: Nuxt 4.7.1 `@nuxt/vite-builder` adds `nuxt:sourcemap-export`. In production, with server maps on, it writes each SSR chunk map as a sidecar `<chunk>.map.json`. It adds `nuxt:sourcemap-import` to `nitro.options.rollupConfig.plugins` in `nitro:build:before`. That `load` hook returns `{ code, map }` for files in the Vite SSR `outDir`, so Nitro composes the maps. Nuxt 5 drops this plugin. `@nuxt/nitro-server` 5 adds `nuxt:ssr-sourcemap` instead, which reads the normal `<chunk>.map` sidecar and strips the `sourceMappingURL` comment. It runs only in separate mode, production, with Nitro `sourcemap` on.
- Evidence: `npm/_nuxt_vite-builder_4.7.1/package/dist/index.mjs:2324-2378`; `npm/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:417-465`, `:3328`. No `SourcemapPreserver` or `.map.json` in `npm/_nuxt_vite-builder_5.0.0-alpha.0/package/dist/vite-DxqNZlVy.mjs` (grep, no match).
- Sentry relevance: the final `.output/server/**/*.map` maps should point to original sources only if this chain works. If a Sentry plugin changes SSR chunks after the map is written (Vite `writeBundle`), the chain breaks. Probe ticket 14 must check `sources` in the final maps.

### F6. `sourcemap: { server, client }` mapping, and where it loses values

- Claim: defaults are `{ server: true, client: dev }` in both versions. A boolean applies to both. Allowed values are `boolean | 'hidden' | 'nosource'`.
- Evidence: `npm/_nuxt_schema_4.7.1/package/dist/index.mjs:240-250`; `npm/_nuxt_schema_4.7.1/package/dist/compatibility-fHYfFIYW.d.mts:2293-2298`; `npm/nuxt_5.0.0-alpha.0/package/dist/config.mjs:571-578`.
- Claim: mapping onto bundler options:
  - Vite `client` env `build.sourcemap` = `vite.build.sourcemap ?? (client === 'nosource' ? true : client)`, or `false` when `client` is falsy. `nosource` adds `sourcemapExcludeSources: true`. Same rule for the Vite `ssr` env with `server`. Evidence: `npm/_nuxt_vite-builder_4.7.1/package/dist/index.mjs:2154-2159`, `:2403`, `:2423`; `npm/_nuxt_vite-builder_5.0.0-alpha.0/package/dist/vite-DxqNZlVy.mjs:91`, `:102`, `:186-191`.
  - nitropack 2: `sourceMap: server === 'nosource' ? true : server`, so `'hidden'` passes through. Evidence: `npm/_nuxt_nitro-server_4.7.1/package/dist/index.mjs:1805`, `:1850`.
  - Nitro 3: `sourcemap: !!server`, so `'hidden'` becomes `true`. The `NitroOptions.sourcemap` type is `boolean`. Nitro passes it to rolldown `output.sourcemap`. Evidence: `npm/_nuxt_nitro-v3-server_4.7.1/package/dist/index.mjs:3836`; `npm/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:3091`; `npm/nitro_3.0.261211-rc/package/dist/types/index.d.mts:2631`; `npm/nitro_3.0.261211-rc/package/dist/_build/rolldown.mjs:49`.
  - `nosource` on Nitro: Nuxt sets `rollupConfig.output.sourcemapExcludeSources`. Nitro 3 merges `rollupConfig` into its rolldown config with `defu`. Evidence: `npm/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:3129`; `npm/nitro_3.0.261211-rc/package/dist/_chunks/nitro6.mjs:43`.
  - Nuxt 5 env mode: Nuxt also sets the top-level Vite `build.sourcemap` from `server`, so the `nitro` environment inherits it. Evidence: `npm/_nuxt_vite-builder_5.0.0-alpha.0/package/dist/vite-DxqNZlVy.mjs:3600`.
- Sentry relevance: with Nitro 3, `sourcemap.server: 'hidden'` does not produce hidden maps. The final server files keep a `sourceMappingURL` comment (unverified at runtime: confirm in probe). The SDK must not assume that the user setting reaches Nitro unchanged. A user `vite.build.sourcemap` overrides both the client and the SSR env, but only when Nuxt's own value for that side is truthy.

### F7. Nuxt 5 default: plugin mode, Nitro as Vite environments

- Claim: with `@nuxt/vite-builder` and Nitro 3, `@nuxt/nitro-server` 5 pushes the `nitro()` plugins from `nitro/vite` into `nuxt.options.vite.plugins`. It passes its own Nitro instance (`_nitro`) and sets the `ssr` service entry to Nuxt's renderer handler. Vite's `createBuilder(config).buildApp()` then builds everything. Nitro's `buildEnvironments` builds the service and client environments, copies public assets, prerenders, fires Nitro `vite:compile:before`, builds the `nitro` environment, closes Nitro, and fires Nitro `compiled`. Nuxt's own `build:done` hook for Nitro is not registered in this mode.
- Evidence: `npm/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:568-631` (`setupNitroViteEnvironment`), `:3662-3663`; `npm/_nuxt_vite-builder_5.0.0-alpha.0/package/dist/vite-DxqNZlVy.mjs:3557-3572` (custom `buildApp` only in separate mode), `:3706-3708`; `npm/nitro_3.0.261211-rc/package/dist/_chunks/nitro6.mjs:217-266`. Docs: https://nuxt.com/docs/5.x/guide/concepts/server-engine ("With Nitro v3 and the default app builder (`@nuxt/vite-builder`), Nitro builds as an environment of the Vite build.").
- Claim: double bundling stays, inside Vite. A Nitro service environment builds to `<nitro buildDir>/vite/services/<name>`. The `nitro` environment imports the built service entry and bundles it again. Nitro's `nitro:service-sourcemap` load hook chains the service maps.
- Evidence: `npm/nitro_3.0.261211-rc/package/dist/_scan-watch.mjs:86-101`; `npm/nitro_3.0.261211-rc/package/dist/_chunks/nitro6.mjs:18`, `:88-92`; `npm/nitro_3.0.261211-rc/package/dist/_build/common.mjs:17720-17737`.
- Unverified: Nuxt sets the `ssr` env `outDir` to `<buildDir>/dist/server` and `input: { server: <app entry> }`. Nitro's `config` hook returns the `ssr` service env with `outDir: <buildDir>/vite/services/ssr`, `input: { index: <renderer> }` and `sourcemap: nitro.options.sourcemap`. Which values win after Vite merges them is not confirmed in code. Nitro's `configEnvironment` sets the client `outDir` to `.output/public` directly, so in env mode the client probably writes straight to `.output/public` (no copy from `.nuxt/dist/client`). Probe ticket 13 must confirm both.
- Sentry relevance: in Nuxt 5 every final artifact comes out of one Vite `buildApp`. A Vite plugin that `applyToEnvironment`s the `nitro` environment sees the final server bundle. A plugin that only targets `ssr` sees the intermediate service bundle (same trap as F4). Nuxt-level hooks for Nitro (`build:done`) run after the server is already built.

### F8. Nuxt 5 env mode patches SSR chunks in `generateBundle`

- Claim: in env mode `@nuxt/nitro-server` 5 adds `nuxt:build-outputs` to the `ssr` environment. For deferred build outputs (`clientManifest`, `clientPrecomputed`, `entryChunkName`, `entryIds`, `ssrStyles`) its `load` emits random sentinel strings. A `generateBundle` hook with `order: 'post'` replaces them in the final (already minified) chunk code and shifts the chunk's `mappings`.
- Evidence: `npm/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:632-677` (rationale, `DEFERRED_KEYS`), `:742-826` (`NuxtBuildOutputsPlugin`).
- Sentry relevance: a Sentry plugin on the `ssr` env that hashes chunk content or injects code in `renderChunk` or a non-post `generateBundle` runs before this rewrite. Its result can go stale. This again favors working on the `nitro` env output.

### F9. `@nuxt/vite-server` (`server.builder: 'vite'`): no Nitro at all

- Claim: `@nuxt/vite-server` is an experimental server builder that uses Vite only. It forces `experimental.viteEnvironmentApi = true` in 4.7.1. In production its `ServerEnvironmentPlugin` points the `ssr` env at `.output/server`, with `index.mjs`, `_chunks/[name]-[hash].mjs`, `resolve.noExternal = true` and `resolve.external = []`. So Vite bundles every dependency once, and nothing re-bundles it. The client goes to `.output/public`. It replaces presets with a "deploy target". Its JSDoc says `useNitro()` throws and `nitro:config` / `nitro:init` never fire. A grep of its dist finds no `nitro:*` hook calls.
- Evidence: `npm/_nuxt_vite-server_4.7.1/package/dist/index.mjs:1667-1708`, `:790`, `:915-932`; `npm/_nuxt_vite-server_5.0.0-alpha.0/package/dist/index.mjs:577`, `:696-722`, `:1484-1560`. Docs: https://nuxt.com/docs/5.x/guide/concepts/server-engine ("`@nuxt/vite-server` doesn't serve the `server/` directory").
- Sentry relevance: a Sentry module that relies on `nitro:config`, `nitro:init` or Nitro plugins does nothing under this builder, and the server init and server error hooks need a `nuxt` variant (F3). Build-side, this is the simplest case: one Vite `ssr` build, no map chain, final files in `.output/server`.

### F10. `nuxt/server` is a portable runtime import, not the Vite server

- Claim: `nuxt/server` is the "portable server surface": request helpers, sessions, validation, CORS, `serverFetch`, `useServerHooks`, typed against `RequestEvent`. Each server builder provides its own implementation. Kit resolves the `nuxt/server` virtual to `useServerBuild(nuxt).runtime.server` when a builder sets it (`@nuxt/vite-server` sets `<buildDir>/vite-server/server.mjs`), else to Nuxt's own `dist/server`. The "Vite server" is the separate `@nuxt/vite-server` builder (F9).
- Evidence: `npm/nuxt_4.7.1/package/dist/server/index.js:13-22` (module doc); `npm/nuxt_4.7.1/package/package.json` (`"./server"` export); `npm/_nuxt_kit_4.7.1/package/dist/internal/index.mjs:1343`, `:1452-1456`; `npm/_nuxt_vite-server_5.0.0-alpha.0/package/dist/index.mjs:1514-1531` (`runtime.server`). Docs: https://nuxt.com/docs/5.x/guide/concepts/server-engine ("Code that imports only from `nuxt/server` therefore runs under every server builder.").
- Sentry relevance: runtime code in the Sentry module that must run under every server builder should import from `nuxt/server`, not from `h3` or `nitro/*`. It has no build-side effect.

### F11. Hooks a Nuxt module can use to reach the final server output

- Claim, by case:
  - Separate mode (4.7.1 all; 5 with a non-env app builder or Nitro 2): `nitro:config` (edit config before `createNitro`), `nitro:init` (get the instance; add Nitro hooks such as `rollup:before`, `compiled`), `nitro:build:before` (just before `prepare` and `build`). Nitro `compiled` fires after the final output is written. Nuxt `close` fires after `build:done`, so after Nitro builds.
  - Env mode (5 default): `nitro:config` and `nitro:init` still fire. `nitro:build:before` is bridged from the Nitro `build:before` hook. Nitro `vite:compile:before` fires before the `nitro` env build. Nitro `compiled` fires after it, but after `nitro.close()`. Vite plugins (`addVitePlugin`) can target the `nitro` environment.
  - `@nuxt/vite-server`: no `nitro:*` hooks. Only Vite hooks, `vite:*` Nuxt hooks, `build:done` and `close`.
- Evidence: `npm/_nuxt_nitro-server_4.7.1/package/dist/index.mjs:1993`, `:2114`, `:2354-2372`; `npm/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:3291`, `:3416`, `:572`, `:626-629`; `npm/nitro_3.0.261211-rc/package/dist/_chunks/nitro6.mjs:259-265`, `:1124-1132`; `npm/nuxt_4.7.1/package/dist/index.mjs:14656-14657`; `npm/nuxt_5.0.0-alpha.0/package/dist/index.mjs:8143-8153`.
- Claim: in separate mode, a module's own `nuxt.hook('build:done')` runs before the Nitro build. Modules install before `bundleServer`, so their hook comes first, and hookable calls hooks in order. This order is inferred from code order, not run.
- Evidence: `npm/nuxt_4.7.1/package/dist/index.mjs:14335`, `:14374`; `npm/nuxt_5.0.0-alpha.0/package/dist/index.mjs:14334`, `:14376`.
- Sentry relevance: no single Nuxt hook marks "final server output written" in all three cases. `close` is the latest Nuxt hook in production builds of both Nitro modes. Nitro `compiled` (through `nitro:init`) is the Nitro-native point. `build:done` is wrong for separate mode. Ticket 07 should pick the upload point from this list.

## Open questions / for other tickets

- 03 / 13: which `outDir`, `input` and `sourcemap` win when Nuxt's `ssr` env config merges with Nitro's `ssr` service env (F7)? Does Nuxt 5 env mode emit two `ssr` entries (`server` and `index`)?
- 04 / 14: does Nitro 3 + `sourcemap.server: 'hidden'` emit a `sourceMappingURL` comment in `.output/server`? Do final `sources` reach `app/` files through both chains (F5, F7)?
- 07: Nitro `compiled` fires after `nitro.close()` in Nitro 3 env mode. Can a hook added in `nitro:init` still run then, and do `close` listeners run first?
- 08: in env mode, do Nuxt's `nitroConfig.rollupConfig.plugins` (impound, runtime config, Sentry's own) apply to the `nitro` Vite environment in production? `nitro6.mjs:833` adds them only in dev.
- 13: does `.output/public` hold client `.map` files in each mode? In separate mode Nitro copies `.nuxt/dist/client/_nuxt` as a whole.
- `experimental.buildCache` (default `false`): on a cache hit Nuxt skips Vite and replays build outputs. Vite plugins then do not run, but Nitro still builds. `npm/nuxt_4.7.1/package/dist/index.mjs:14627-14637`.
- Nuxt 5 ships `@nuxt/nitro-compat`, which lets `@nuxt/nitro-server` 5 accept `nitro2` server variants. Not researched.
