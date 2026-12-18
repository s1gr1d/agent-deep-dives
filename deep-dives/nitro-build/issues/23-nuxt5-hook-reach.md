# Which Nuxt module hooks reach the final server output in Nuxt 5 alpha?

Type: research
Mode: AFK
Status: resolved
Blocked by: 13
Skills: research, unslop

## Question

With the Nuxt 5 alpha probe: do Nuxt's `nitro.rollupConfig.plugins` apply to the production `nitro` Vite environment? Do Nitro `close` hooks run twice? Which hook sees the final `.output/server` files, for each Nitro major that Nuxt 4.7.1 and Nuxt 5 can run? Research 10 has the claims.

## Answer

Four probes with a hook-logging module (`~/Documents/DEV/nitro-probes/hooks-*`, tools in `_hooks-tools/`): Nuxt 5 + Nitro 3, Nuxt 5 + Nitro 2 (`@nuxt/nitropack-server`), Nuxt 4 + Nitro 2, Nuxt 4 + Nitro 3.

- Yes: `nitro.rollupConfig.plugins` (added in `nitro:config`, `nitro:init` or `build:config`) run in the production `nitro` Vite environment of Nuxt 5. Vite reads `build.rolldownOptions.plugins`. `addVitePlugin` never reaches `nitro`.
- Yes: Nitro `close` runs two times in Nuxt 5 + Nitro 3, the first time before `compiled`. One time in the other variants.
- Final files in all four variants: `writeBundle` of a Nitro bundler plugin, Nitro `compiled`, Nuxt `close`. `build:done` is final only in Nuxt 5 + Nitro 3. `closeBundle` runs only there.
- Safe everywhere: inject in a `nitroConfig.rollupConfig.plugins` plugin (by `writeBundle`), upload in Nuxt `close` or Nitro `compiled`.

Findings: [../research/23-nuxt5-hook-reach.md](../research/23-nuxt5-hook-reach.md)
