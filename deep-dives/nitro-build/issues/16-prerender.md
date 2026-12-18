# What does prerendering add to the build?

Type: research
Mode: AFK
Status: resolved
Blocked by: 01
Skills: research, unslop

## Question

Light pass. When Nitro prerenders, which extra bundle is built and run during `build`? Does app code (and so Sentry init) run at build time? Does the prerender bundle produce its own maps, and do they end up in `.output`?

## Answer

- Prerender makes a second Nitro instance (`nitro-prerender` preset). It bundles the whole app again into `node_modules/.nitro/prerender/` (v2: `.nitro/prerender/`) and runs it during `build`: v3 in a Node worker thread, v2 in the main thread of the build process.
- App code (so a Sentry init in a plugin or ssr service) runs at build time with `import.meta.dev = false`, `import.meta.prerender = true`, `import.meta.preset = "nitro-prerender"`, always as a Node bundle. `NODE_ENV` is not replaced in v3 (v2: `"prerender"` in bundled code).
- The prerender bundle writes maps when `sourcemap` is on. None of its files reach `.output`; only the pages in `.output/public/`.
- Modules run twice. `build:before`, `build:config`/`rollup:before` and `compiled` fire on the prerender instance; `close` does not. In plugin mode the prerender bundle uses rolldown, so Vite plugins do not run on it.
- Existing Sentry guards (`preset === 'nitro-prerender'`, Nuxt init skip) match this. Details: [research/16-prerender.md](../research/16-prerender.md).
