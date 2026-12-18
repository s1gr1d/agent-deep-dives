# What do the node-server, vercel and cloudflare-module presets do after bundling?

Type: research
Mode: AFK
Status: resolved
Blocked by: None
Skills: research, unslop

## Question

For the `node-server`, `vercel` and `cloudflare-module` presets (v3 first, then the v2 delta): which steps run after the bundler writes its output? List moved, renamed, copied or rewritten files, extra entry wrappers, generated config (`.vc-config.json`, `wrangler.json`), and any later bundling outside Nitro (for example wrangler bundles again with esbuild). Which of these steps can break source maps or debug IDs?

## Answer

All three presets keep the bundled JS and `.map` files byte for byte. Preset post-steps run in the `compiled` hook and only add, copy or delete files. `node-server` has no post-step. `vercel` (v3) writes `config.json` and `__server.func/.vc-config.json`, symlinks or copies `__server.func` for ISR, `functionRules`, schedules and observability routes, and can delete files through `excludeFiles`. `cloudflare-module` writes `server/wrangler.json`, `<rootDir>/.wrangler/deploy/config.json`, `.output/package.json` and `package-lock.json`. Its only code rewrite (`renderChunk`, order `post`) runs inside the bundler and chains the map.

Two steps can break maps or debug IDs. (1) Nitro v2 writes no `no_bundle`, so `wrangler deploy` bundles the Nitro output again with esbuild. v3 sets `no_bundle: true`, unless the user sets it to false. (2) v3 `vercel` sets `shouldAddSourcemapSupport: true` when `sourcemap` is on, which can remap stack traces at runtime (unverified).

Details: [../research/06-preset-post-bundle-steps.md](../research/06-preset-post-bundle-steps.md)
