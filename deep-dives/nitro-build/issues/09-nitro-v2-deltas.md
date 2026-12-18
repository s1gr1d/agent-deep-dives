# What changes on the build side in Nitro v2 compared with v3?

Type: research
Mode: AFK
Status: resolved
Blocked by: None
Skills: research, unslop

## Question

For `nitropack` 2.14.0, compare with the v3 findings: builder (rollup only?), hooks, source map options and defaults, externals and tracing, presets, the programmatic API that host frameworks call, and dev server. List only the differences that matter for a build tool.

## Starting points

- `_sources/git/nitro-v2` (moved repo `nitrojs/nitro-v2`), `_sources/npm/nitropack_2.14.0`

## Answer

nitropack 2.14.0 builds with rollup 4 only. It has no Vite plugin mode, no `build:config` hook and no `buildPlugins`. The only config hook is `rollup:before`, and `compiled` is the last build hook.
Its map option is `sourceMap` (camelCase), default `true`, and it accepts `"hidden"`. v3 uses `sourcemap`, default `false`, has no alias for the old key, and has no `"hidden"` in its type.
Both majors blank `mappings` for chunks built only from `node_modules`. Only v3 deletes `sourcesContent`/`x_google_ignoreList` and renames virtual sources.
On Node presets, v2 keeps npm dependencies external and copies them with `@vercel/nft` into `server/node_modules`. v3 bundles them into `_libs/*`. `cloudflare-module` bundles everything in both majors, but v2 minifies it with terser. The v2 Vercel function directory is `__fallback.func` (v3: `__server.func`).
Nuxt 4.7.1 and SolidStart 1 (vinxi) call the same v2 `createNitro`/`build` API.
Findings: [../research/09-nitro-v2-deltas.md](../research/09-nitro-v2-deltas.md)
