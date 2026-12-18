# 23: Which Nuxt module hooks reach the final server output in Nuxt 5 alpha?

Ticket: [../issues/23-nuxt5-hook-reach.md](../issues/23-nuxt5-hook-reach.md). Researched 2026-12-17. I built four probes and logged every hook. I read the published packages to explain each result.

## Answer

- **Do `nitro.rollupConfig.plugins` apply to the production `nitro` Vite environment in Nuxt 5?** Yes. A rollup plugin that a module adds in `nitro:config`, in `nitro:init` or in Nitro `build:config` runs once in the `nitro` environment. It does not run in `client` or `ssr`. Its `writeBundle` and `closeBundle` see the final `.output/server/index.mjs` and its map (F1).
- **Do Nitro `close` hooks run two times?** Yes, in Nuxt 5 + Nitro 3 only. The first call comes before Nitro `compiled`, the second comes after Nuxt `close`. In Nuxt 4 + Nitro 2, Nuxt 4 + Nitro 3 and Nuxt 5 + Nitro 2, Nitro `close` runs one time, as the last hook (F3).
- **Which hook sees the final server files?** In all four variants: `writeBundle` of a plugin in Nitro's bundler config, Nitro `compiled`, Nuxt `close`. Nuxt `build:done` sees them only in Nuxt 5 + Nitro 3. In the other three variants it runs before Nitro starts (F4).
- **A surprise:** `addVitePlugin` never reaches the `nitro` environment. `@nuxt/kit` limits it to `client` and `ssr`. A plugin that a module pushes to `nuxt.options.vite.plugins` without `applyToEnvironment` does reach `nitro` (F2).

## Method

- Probes in `~/Documents/DEV/nitro-probes/` (short: `P/`). Each is a copy of the ticket 13 Nuxt app (`sourcemap: { server: true, client: true }`, preset `node-server`) plus `modules/hook-reach.ts`:
  - `P/hooks-nuxt5`: Nuxt 5.0.0-alpha.0 + `nitro` 3.0.261211-rc. Plugin mode (`nitroViteEnvironment: true`).
  - `P/hooks-nuxt5-nitro2`: Nuxt 5.0.0-alpha.0 + `nitropack` 2.14.0 + `@nuxt/nitropack-server` 5.0.0-alpha.0. Separate mode (`nitroViteEnvironment: false`, `serverBuild: "separate"`). This variant is not in the ticket. I added it because Nuxt 5 can run Nitro 2 (research 10 F1).
  - `P/hooks-nuxt4-nitro2`: Nuxt 4.7.1, default nitropack 2. Embedded.
  - `P/hooks-nuxt4-nitro3`: Nuxt 4.7.1 + `nitro` 3.0.261211-rc. Embedded.
- Tools in `P/_hooks-tools/` (`README.md` has the details). `hook-reach.mjs` logs Nuxt hooks, Nitro hooks (registered in `nitro:init`), two Vite plugins (one through `addVitePlugin`, one pushed to `nuxt.options.vite.plugins`) and three rollup plugins (added in `nitro:config`, in `nitro:init`, and in Nitro `build:config` (v3) or `rollup:before` (v2)). Each log line holds the sha1 and mtime of `.output/server/index.mjs`, `.output/server/index.mjs.map` and `.output/nitro.json`.
- `run.sh` deletes `.output`, `.nuxt` and `node_modules/.nitro`, builds one time with `~/Library/pnpm/bin/pnpm build` (pnpm 12.21.0, Node.js 24.22.3), and writes a last line after the build process stops. "Final" means: same sha1 and mtime as after the process stops. No hook saw a file that changed later, so each file is either absent or final.
- Results: `P/<probe>/outputs/server-true/hooks.md` (timeline and per-hook table), `hooks.jsonl`, `build.log`. I ran `hooks-nuxt5` two times. The order was the same.
- Short paths for package sources: `NPM/` = `P/_sources/npm/`.

## Per-variant tables

Column "#" is the line number in the probe log (`hooks.md`), so it gives the order. "Final output" is the state of `.output/server/index.mjs` and `.map` at that moment. "no" means that the files do not exist yet. A row with "0" runs was registered but never ran.

### Nuxt 5.0.0-alpha.0 + Nitro 3 (plugin mode)

Source: `P/hooks-nuxt5/outputs/server-true/hooks.md`.

| hook | runs | # | final output |
| --- | --- | --- | --- |
| Nuxt `modules:done` | 1 | 2 | no |
| Nuxt `nitro:config` | 1 | 3 | no |
| Nuxt `nitro:init` | 1 | 4 | no |
| Nuxt `build:before` | 1 | 6 | no |
| Nuxt `vite:extend` | 1 | 7 | no |
| Nuxt `vite:extendConfig` | 2 (`client`, `ssr`) | 8, 10 | no |
| Nuxt `vite:configResolved` | 2 (`client`, `ssr`) | 9, 11 | no |
| Nitro `build:before` | 1 | 12 | no |
| Nuxt `nitro:build:before` | 1 | 13 | no |
| Nitro `build:config` (`builder: "vite"`, rolldown) | 1 | 14 | no |
| Vite plugin `writeBundle` / `closeBundle` [client] (both plugins) | 1 each | 21-24 | no |
| Vite plugin `writeBundle` / `closeBundle` [ssr] (both plugins) | 1 each | 25-28 | no |
| Vite plugin `buildApp` post, pushed to `vite.plugins` | 1 | 29 | no |
| Nitro `vite:compile:before` | 1 | 30 | no |
| Nuxt `nitro:build:public-assets` | 1 | 31 | no |
| Rollup plugin `buildStart` [nitro] (each of 3 slots) | 1 each | 33-35 | no |
| Rollup plugin `generateBundle` [nitro] (each of 3 slots) | 1 each | 36-38 | no |
| Vite plugin pushed to `vite.plugins`: `writeBundle` [nitro] | 1 | 39 | yes |
| Rollup plugin `writeBundle` [nitro] (each of 3 slots) | 1 each | 40-42 | yes |
| Vite plugin pushed to `vite.plugins`: `closeBundle` [nitro] | 1 | 43 | yes |
| Rollup plugin `closeBundle` [nitro] (each of 3 slots) | 1 each | 44-46 | yes |
| Nitro `close` (first call) | 1 of 2 | 47 | yes, `nitro.json` absent |
| Nitro `compiled` | 1 | 48 | yes, `nitro.json` absent |
| Vite plugin `buildApp` post, through `addVitePlugin` | 1 | 49 | yes |
| Nuxt `build:done` | 1 | 50 | yes |
| Nuxt `close` | 1 | 51 | yes |
| Nitro `close` (second call) | 2 of 2 | 52 | yes |
| `addVitePlugin` plugin, any hook [nitro] | 0 | | |
| Nuxt `vite:compiled` | 0 | | |

### Nuxt 5.0.0-alpha.0 + Nitro 2 (separate mode)

Source: `P/hooks-nuxt5-nitro2/outputs/server-true/hooks.md`.

| hook | runs | # | final output |
| --- | --- | --- | --- |
| Nuxt `nitro:config`, `nitro:init` | 1 each | 3, 4 | no |
| Nuxt `vite:extendConfig`, `vite:configResolved` | 2 each | 8-11 | no |
| Vite plugin `configResolved` (each plugin) | 3 | 12-17 | no |
| Vite plugin `writeBundle` / `closeBundle` [client], [ssr] | 1 each | 20-23, 27-30 | no |
| Nuxt `vite:compiled` | 2 | 24, 31 | no |
| Vite plugin `buildApp` post (both plugins) | 1 each | 32, 33 | no |
| Nuxt `build:done` | 1 | 34 | no |
| Nuxt `nitro:build:before` | 1 | 35 | no |
| Nitro `build:before`, `rollup:before` | 1 each | 36, 37 | no |
| Nuxt `nitro:build:public-assets` | 1 | 38 | no |
| Rollup plugin `buildStart`, `generateBundle` (each of 3 slots) | 1 each | 39-44 | no |
| Rollup plugin `writeBundle` (each of 3 slots) | 1 each | 45-47 | yes |
| Rollup plugin `closeBundle` | 0 | | |
| Nitro `compiled` | 1 | 48 | yes |
| Nuxt `close` | 1 | 49 | yes |
| Nitro `close` | 1 | 50 | yes |

### Nuxt 4.7.1 + Nitro 2 (embedded)

Source: `P/hooks-nuxt4-nitro2/outputs/server-true/hooks.md`.

| hook | runs | # | final output |
| --- | --- | --- | --- |
| Nuxt `nitro:config`, `nitro:init` | 1 each | 3, 4 | no |
| Nuxt `vite:extendConfig`, `vite:configResolved` | 2 each | 8-9, 19-20 | no |
| Vite plugin `configResolved` (each plugin) | 2 | 10-11, 21-22 | no |
| Vite plugin `writeBundle` / `closeBundle` [client], [ssr] | 1 each | 14-17, 25-28 | no |
| Nuxt `vite:compiled` | 2 | 18, 29 | no |
| Nuxt `build:done` | 1 | 30 | no |
| Nuxt `nitro:build:before` | 1 | 31 | no |
| Nitro `build:before`, `rollup:before` | 1 each | 32, 33 | no |
| Nuxt `nitro:build:public-assets` | 1 | 34 | no |
| Rollup plugin `buildStart`, `generateBundle` (each of 3 slots) | 1 each | 35-40 | no |
| Rollup plugin `writeBundle` (each of 3 slots) | 1 each | 41-43 | yes |
| Rollup plugin `closeBundle` | 0 | | |
| Nitro `compiled` | 1 | 44 | yes |
| Nuxt `close` | 1 | 45 | yes |
| Nitro `close` | 1 | 46 | yes |

### Nuxt 4.7.1 + Nitro 3 (embedded)

Source: `P/hooks-nuxt4-nitro3/outputs/server-true/hooks.md`. Same order as Nuxt 4 + Nitro 2. The only difference: Nitro `build:config` (`builder: "rolldown"`) at #33 instead of `rollup:before`. The rollup plugins run in rolldown 1.3.4.

| hook | runs | # | final output |
| --- | --- | --- | --- |
| Nuxt `build:done` | 1 | 30 | no |
| Nuxt `nitro:build:before` | 1 | 31 | no |
| Nitro `build:before`, `build:config` | 1 each | 32, 33 | no |
| Rollup plugin `writeBundle` (each of 3 slots) | 1 each | 41-43 | yes |
| Rollup plugin `closeBundle` | 0 | | |
| Nitro `compiled` | 1 | 44 | yes |
| Nuxt `close` | 1 | 45 | yes |
| Nitro `close` | 1 | 46 | yes |

## Latest safe points

"Inject" means: write debug IDs into the server JS and maps. It must happen before a preset copies server files. The `vercel` preset copies them in its `compiled` hook, and preset `compiled` hooks run before module `compiled` hooks (research 07 F3, F4). "Upload" must happen after the preset `compiled` hooks.

| variant | latest safe inject | latest safe upload |
| --- | --- | --- |
| Nuxt 5 + Nitro 3 | `closeBundle` [nitro] of a plugin in `nitroConfig.rollupConfig.plugins` (#44). `renderChunk` of the same plugin for in-bundle injection. | Nuxt `close` (#51). Nitro `compiled` (#48) also sees final files. Not Nitro `close`: its first call (#47) comes before `compiled`. |
| Nuxt 5 + Nitro 2 | `writeBundle` of a plugin in `nitroConfig.rollupConfig.plugins` (#45) | Nitro `close` (#50), or Nuxt `close` (#49) |
| Nuxt 4 + Nitro 2 | `writeBundle` of the same plugin (#41) | Nitro `close` (#46), or Nuxt `close` (#45) |
| Nuxt 4 + Nitro 3 | `writeBundle` of the same plugin (#41) | Nitro `close` (#46), or Nuxt `close` (#45) |

One choice works in all four: inject in a plugin in `nitroConfig.rollupConfig.plugins` (no later than `writeBundle`), upload in Nuxt `close` or Nitro `compiled`. Each runs one time per build in every variant.

## Findings

### F1. `nitro.rollupConfig.plugins` run in the production `nitro` Vite environment

- Claim: in Nuxt 5 + Nitro 3, rollup plugins from all three slots (`nitroConfig.rollupConfig.plugins` in `nitro:config`, `nitro.options.rollupConfig.plugins` in `nitro:init`, the config in Nitro `build:config`) run `buildStart`, `generateBundle`, `writeBundle` and `closeBundle` one time each, with `this.environment.name === "nitro"`. They do not run in `client` or `ssr`. The reason: Nitro merges `nitro.options.rollupConfig` into its bundler config, and passes that config as `build.rolldownOptions` of the `nitro` environment. Vite adds `build.rolldownOptions.plugins` to each environment through its `vite:rollup-options-plugins` plugin. The dev-only branch in Nitro's `applyToEnvironment` is a second path for dev. It does not limit production. This closes the open question in research 10 ("`nitro6.mjs:833` adds them only in dev").
- Evidence: `P/hooks-nuxt5/outputs/server-true/hooks.md` #33-46. `NPM/nitro_3.0.261211-rc/package/dist/_chunks/nitro6.mjs:43` (merge with `nitro.options.rollupConfig`), `:830-834` (dev-only branch); `NPM/nitro_3.0.261211-rc/package/dist/_scan-watch.mjs:42-48` (`rolldownOptions: ctx.bundlerConfig.rolldownConfig`); `NPM/vite_8.4.4/package/dist/node/chunks/node.js:35432-35435`.
- Sentry relevance: the current Sentry Nuxt module adds `sentryRollupPlugin` in `nitro:config` and a map deletion plugin in `nitro:init` (`packages/nuxt/src/vite/sourceMaps.ts:120-189`). Both reach the final Nuxt 5 server bundle. Nuxt 5 needs no other slot for them.

### F2. `addVitePlugin` stops at `client` and `ssr`; a plain `vite.plugins` entry reaches `nitro`

- Claim: `@nuxt/kit` 4.7.1 and 5.0.0-alpha.0 wrap each plugin from `addVitePlugin` in an `applyToEnvironment` that allows only `client`, `ssr` and the names in `nuxt._appServerEnvironments`. Only `@nuxt/vite-server` sets that set. So the `addVitePlugin` plugin never runs a hook in the `nitro` environment. A plugin that the module pushes to `nuxt.options.vite.plugins` (no `applyToEnvironment`) runs in `nitro`. Its `writeBundle` and `closeBundle` see the final files. `buildApp` hooks ignore `applyToEnvironment`. Their order follows the plugin array. A module pushes to `vite.plugins` before `bundleServer` adds the `nitro()` plugins, so that plugin's `buildApp` post runs before Nitro builds (#29). `addVitePlugin` adds its plugin in `vite:extend`, after the `nitro()` plugins, so its `buildApp` post runs after `compiled` (#49).
- Evidence: `P/hooks-nuxt5/outputs/server-true/hooks.md` #17-29, #32, #39, #43, #49. `NPM/_nuxt_kit_5.0.0-alpha.0/package/dist/index.mjs:1511-1562`; `NPM/_nuxt_kit_4.7.1/package/dist/index.mjs:1477-1504`; `NPM/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:609` (`nitro()` plugins pushed to `vite.plugins`); `NPM/nuxt_5.0.0-alpha.0/package/dist/index.mjs:14334`, `:14376` (modules, then `bundleServer`); `NPM/vite_8.4.4/package/dist/node/chunks/node.js:36027-36042` (`buildApp` order).
- Sentry relevance: in Nuxt 5, a server-side Sentry Vite plugin added with `addVitePlugin` only touches the intermediate `ssr` service output, which Nitro bundles again. To use a Vite plugin on the final server bundle, the module must add it to `vite.plugins` itself and scope it to `nitro`. The current client plugin (`server: false`) is not affected.

### F3. Nitro `close` runs two times in Nuxt 5 + Nitro 3, one time elsewhere

- Claim: in Nuxt 5 + Nitro 3, Nitro's `buildEnvironments` calls `nitro.close()` after the `nitro` environment build and before `compiled` (#47). Later, Nuxt `close` calls `nitro.hooks.callHook("close")` directly (#52). That call skips the promise that `nitro.close()` keeps, so the hooks run again. In the other three variants, only the Nuxt `close` forward calls Nitro `close`, so it runs one time, as the last hook.
- Evidence: `P/hooks-nuxt5/outputs/server-true/hooks.md` #47, #52; the other three `hooks.md` files (one Nitro `close` each). `NPM/nitro_3.0.261211-rc/package/dist/_chunks/nitro6.mjs:264-265`; `NPM/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:3483`; `NPM/_nuxt_nitro-server_4.7.1/package/dist/index.mjs:2169`; `NPM/_nuxt_nitro-v3-server_4.7.1/package/dist/index.mjs:4218`. Confirms the research 07 guess ("`close` hooks probably run twice").
- Sentry relevance: a Nitro `close` hook that uploads or deletes maps runs two times in Nuxt 5, and the first run comes before preset `compiled` hooks. Use Nuxt `close` or Nitro `compiled`, or make the hook run one time only.

### F4. Nuxt `build:done` reaches the final output only in Nuxt 5 + Nitro 3

- Claim: in Nuxt 5 + Nitro 3, the server builds inside `builder.bundle()`, so `build:done` (#50) comes after Nitro `compiled`. In Nuxt 4 (both Nitro majors) and in Nuxt 5 + Nitro 2, the server builder starts Nitro in its own `build:done` hook. A module's `build:done` hook was registered first, so it runs before Nitro starts (#30, #34). `buildNuxt` calls Nuxt `close` right after `build:done` in production builds, so Nuxt `close` is final in all four variants. `nitro:build:before` is always before the final files. In Nuxt 5 + Nitro 3 it is bridged from Nitro `build:before` (#12, #13) and runs before any Vite environment builds. Nuxt `vite:compiled` does not run in Nuxt 5 + Nitro 3. It runs two times elsewhere.
- Evidence: the four `hooks.md` files. `NPM/nuxt_5.0.0-alpha.0/package/dist/index.mjs:8144-8153`; `NPM/nuxt_4.7.1/package/dist/index.mjs:14650-14657`; `NPM/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:572`, `:626`.
- Sentry relevance: never upload server maps in `build:done`. In three of four variants no server file exists yet. The current module uses `close` to delete maps (`packages/nuxt/src/vite/sourceMaps.ts:191-195`). The probes show that `close` is final in all four variants.

### F5. `closeBundle` of Nitro bundler plugins runs only in Nuxt 5 + Nitro 3

- Claim: in Nuxt 5 + Nitro 3, Vite closes the `nitro` environment bundle, so `closeBundle` runs (#44-46). In the other three variants Nitro never closes its rollup or rolldown bundle, so `closeBundle` never runs. `writeBundle` runs in all four and sees final files.
- Evidence: the four `hooks.md` files. `NPM/vite_8.4.4/package/dist/node/chunks/node.js:35618` (`bundle.close()` in `finally`); research 07 F1 (Nitro CLI path has no `bundle.close()`).
- Sentry relevance: the Sentry rollup plugin in `nitroConfig.rollupConfig.plugins` must finish its server work (inject, upload, delete) in `writeBundle` or earlier. Work in `closeBundle` is lost in Nuxt 4 and in Nuxt 5 + Nitro 2.

### F6. `nitro.json` comes after `compiled` in Nuxt 5 + Nitro 3

- Claim: in Nuxt 5 + Nitro 3, `.output/nitro.json` does not exist in Nitro `compiled` (#48). It exists at the next hook (#49). In the other three variants it exists in `compiled`.
- Evidence: `P/hooks-nuxt5/outputs/server-true/hooks.md` #47-49 (column `nitro.json`). `NPM/nitro_3.0.261211-rc/package/dist/_chunks/nitro6.mjs:265-267` (`compiled`, then `compressPublicAssets`, then `writeBuildInfo`).
- Sentry relevance: a Nitro `compiled` hook that reads `nitro.json` (for example to read the preset or the Nitro version) gets nothing in Nuxt 5. Read `nitro.options` instead.

### F7. Nuxt 5 + Nitro 2 builds like Nuxt 4, not like Nuxt 5 + Nitro 3

- Claim: `@nuxt/nitropack-server` 5.0.0-alpha.0 is published. With it and `nitropack` installed, Nuxt 5 reports `serverBuild: "separate"`, engine `nitro` major 2, and `nitroViteEnvironment: false`. The hook order is the Nuxt 4 order: Vite builds `client` and `ssr`, then `build:done`, then Nitro (rollup). One difference: Vite builds both environments in one `buildApp`, so the Vite plugins see `configResolved` three times and `buildApp` post one time, before `build:done`.
- Evidence: `P/hooks-nuxt5-nitro2/outputs/server-true/hooks.jsonl` line 1 (`serverBuilderMeta`); `hooks.md` #12-50. `pnpm view @nuxt/nitropack-server versions` lists `5.0.0-alpha.0`.
- Sentry relevance: the Nuxt major does not choose the hook order. Read `nuxt.options.experimental.nitroViteEnvironment` or `nuxt._serverBuilder.meta.serverBuild` in module setup to know which order applies.

## Limits

- Preset `node-server` only. I did not check `vercel` or `cloudflare-module`. The inject and upload rules above take the Vercel copies from research 07 F4. They were not run here.
- I checked only `.output/server/index.mjs` and its map. Other chunks are written in the same bundler `write`, so I expect them to behave the same, but I did not check them.
- One `nuxt build` per variant, no prerender routes, no `nuxt generate`. `prerender:*` hooks did not run.

## Open questions

- Does `nuxt generate` or a prerendered route change the order? Nitro prerenders before the `nitro` environment build in Nuxt 5 (research 07), and after the build in Nuxt 4.
- With the `vercel` preset, do the `.func` copies exist at Nuxt `close` in all four variants? A probe like this one with `nitro.preset: 'vercel'` can answer it.
- Nuxt 5 + `@nuxt/vite-server` (no Nitro): only Vite and Nuxt hooks run. Which hook is final there? Not probed.
