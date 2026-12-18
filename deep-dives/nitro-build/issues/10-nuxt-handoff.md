# How do Nuxt 4 and Nuxt 5 alpha hand their build to Nitro?

Type: research
Mode: AFK
Status: resolved
Blocked by: None
Skills: research, unslop

## Question

For Nuxt 4.7.1 (Nitro v2) and Nuxt 5.0.0-alpha.0 (Nitro v3): which integration mode does each use? Who builds the client and the SSR bundle (`@nuxt/vite-builder`), and how does that output get into Nitro (double bundling)? How does `sourcemap: { server, client }` map onto Vite and Nitro options? What is `nuxt/server`, and what does the Vite server change? Which hooks can a Nuxt module use to reach the final server output?

## Starting points

- https://nuxt.com/docs/4.x/guide/concepts/server-engine
- https://nuxt.com/docs/5.x/guide/concepts/server-engine#nuxtserver-utilities
- `_sources/npm/nuxt_*`, `_sources/npm/_nuxt_vite-builder_*`, `_sources/npm/_nuxt_nitro-server_*`

## Answer

- Nuxt 4.7.1 uses embedded mode only. `@nuxt/nitro-server` (nitropack 2) is the default. `@nuxt/nitro-v3-server` is used when the project installs `nitro`. Vite builds the SSR bundle to `.nuxt/dist/server`, and Nitro bundles it again in the Nuxt `build:done` hook. A load hook chains the maps.
- Nuxt 5.0.0-alpha.0 with `@nuxt/vite-builder` uses plugin mode (`nitro/vite`). Nitro builds as Vite environments inside `buildApp`, before `build:done`. Double bundling stays: Vite builds the `ssr` service, and then the `nitro` environment bundles it again.
- `server.builder: 'vite'` (`@nuxt/vite-server`) has no Nitro. One Vite `ssr` build writes `.output/server`, and no `nitro:*` hooks fire.
- `sourcemap.server` reaches Vite as is. Nitro 2 gets it as is. Nitro 3 gets `!!server`, so `'hidden'` becomes `true`.
- No single Nuxt hook marks "final server output written" in every mode. Use Nitro `compiled` (through `nitro:init`) or Nuxt `close`. Do not use `build:done`.
- `nuxt/server` is a portable runtime import surface. It is not the Vite server.

Findings: [../research/10-nuxt-handoff.md](../research/10-nuxt-handoff.md)
