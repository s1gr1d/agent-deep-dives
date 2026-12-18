# Why do SolidStart 2 final server maps lose the original sources?

Type: research
Mode: AFK
Status: resolved
Blocked by: None
Skills: research, unslop

## Question

The probe analysis shows that SolidStart 2.2.5 final server maps have no mapping or are one line off, and `_ssr/ssr.mjs.map` loses the `src/` files. Which plugin or step in the `ssr` or `nitro` environment breaks the chain? Is it a SolidStart bug, a Nitro bug, or a config that a user (or an SDK) can set? Research 14 and the `solidstart2` probe have the data.

## Answer

- The `ssr` service maps are correct. The chain breaks in the `nitro` environment: SolidStart passes `.js` to `vite-plugin-solid`, so the `solid` plugin runs Babel again on the service files.
- Root cause: `vite-plugin-solid` 2.11.17 does not set Babel `inputSourceMap: false` (`dist/esm/index.mjs:442-454`). Babel reads the service `.map` from the `//# sourceMappingURL=` comment and returns a map that is already joined. Nitro's `nitro:service-sourcemap` load map is then applied a second time: `boom.ts:1:0` instead of `2:8`, and `ssr.mjs` keeps only `node_modules` sources.
- Owner: `vite-plugin-solid` (bug). SolidStart 2.2.5 makes it visible (`.js` extension, plugin in all environments). Nitro could prevent it by removing the comment in `service-sourcemap.ts:22`.
- Workarounds, tested: `solidStart({ solid: { babel: { inputSourceMap: false } } })`, `solidStart({ solid: { exclude: [/\/vite\/services\//] } })`, or an SDK plugin in the `nitro` environment (`transform.order: 'pre'`) that removes the comment from service files.
- TanStack Start has no second transform of the service files.
- Findings: [research/24-solidstart2-map-chain.md](../research/24-solidstart2-map-chain.md). Probes: `~/Documents/DEV/nitro-probes/ss2-mapchain/`, `ss2-mapchain-tanstack/`.
