# What source map output does Nitro v3 produce, by default and per option?

Type: research
Mode: AFK
Status: resolved
Blocked by: None
Skills: research, unslop

## Question

In Nitro v3, per integration mode: what is the default of `sourcemap` (dev and build)? What do `sourcemap`, `sourcemapMinify` and related options do? Are `sourcesContent` and the `sources` paths (absolute or relative, relative to what) correct after the output moves? Where do `.map` files land? Can a server or client map end up in `.output/public/` and be served? Is a `//# sourceMappingURL` comment kept?

Client maps are in scope only where Nitro changes them.

## Starting points

- `_sources/git/nitro-v3` (config defaults, rollup/rolldown config, sourcemap minify plugin)

## Answer

- `sourcemap` is `false` for builds and `true` in dev (`nitro-dev`). Nitro passes the value unchanged to the bundler, so the untyped `"hidden"` works. In plugin mode, only `nitro.sourcemap` controls server maps; Vite root `build.sourcemap` does not.
- `.map` files land next to each chunk in `output.serverDir`, with a `//# sourceMappingURL` comment. `sources` are relative to the `.map` file. In plugin mode, `nitro:service-sourcemap` chains the intermediate service maps.
- By default, `nitro:sourcemap` deletes `sourcesContent` and empties `mappings` of pure `node_modules` maps. `experimental.sourcemapMinify: false` stops it, but the `rollup` builder and Vite 7 plugin mode still force `sourcemapExcludeSources: true` (Vite 7: the user value cannot win).
- Server maps never go to the public dir. Client maps follow Vite `build.sourcemap`, go to `output.publicDir`, and Nitro serves them. Vercel adds `shouldAddSourcemapSupport` when maps are on.
- Unverified: `nitro:server-main` returns `map: null` after it adds 45 characters to line 1 of the entry chunk.

Findings: [research/04-source-map-output.md](../research/04-source-map-output.md)
