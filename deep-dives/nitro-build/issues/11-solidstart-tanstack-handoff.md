# How do SolidStart v1, SolidStart v2 and TanStack Start hand their build to Nitro?

Type: research
Mode: AFK
Status: resolved
Blocked by: None
Skills: research, unslop

## Question

For SolidStart 1.5.1 (vinxi + Nitro v2), SolidStart 2.2.5 and TanStack Start 1.170.1: which integration mode does each use? How is the SSR code built and handed to Nitro? Is Nitro required or optional (TanStack Start can deploy without Nitro)? Do server function compilers ("use server", `createServerFn`) transform code in a way that affects source maps? Where can a Vite plugin see the final server output?

## Starting points

- `_sources/npm/_solidjs_start_*`, `_sources/npm/vinxi_0.5.11`, `_sources/npm/_tanstack_react-start_1.170.1`, `_sources/npm/_tanstack_start-plugin-core`

## Answer

- SolidStart 1.5.1 uses embedded mode: vinxi builds each Vite router (`ssr`, `client`, `server-fns`) in a child process into `.vinxi/build/`, then calls nitropack 2 `createNitro` + `build`, which bundles the router output again. Nitro is required. A Vite plugin never sees the final server output; only a Nitro module (`server.modules`) does.
- vinxi minifies the server routers and sets no Vite source maps. Nitro v2 writes maps by default but does not read input maps, so default `.output` maps stop at minified `.vinxi` code.
- SolidStart 2.2.5 and TanStack Start 1.170.1 are Vite plugin arrays with `client` + `ssr` environments. Nitro is optional (`nitro()` from `nitro/vite`, plugin mode). Nitro makes `ssr` a service with its own `outDir` and `sourcemap`, then builds the final bundle as the Vite `nitro` environment, where a Vite plugin can see it.
- Server function compilers: SolidStart 2 hoists in place with a Babel map. SolidStart 1 (TanStack directive compiler) and TanStack Start (`createServerFn`) extract handlers into query-suffixed modules (`?tsr-directive-use-server=`, `?tss-serverfn-split`). Whether the query reaches `sources` is unverified (probe 14).

Findings: [../research/11-solidstart-tanstack-handoff.md](../research/11-solidstart-tanstack-handoff.md)
