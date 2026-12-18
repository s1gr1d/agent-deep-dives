# How does Nitro decide what to bundle and what to trace into node_modules?

Type: research
Mode: AFK
Status: resolved
Blocked by: None
Skills: research, unslop

## Question

In Nitro v3 and v2: how are dependencies bundled, externalized or traced (nft, `externals`, `noExternals`, `traceDeps`, `inline`, preset defaults)? What ends up in `.output/server/node_modules`? What does this mean for source maps of dependency code, and for OTel and orchestrion, which can only patch a module that is loaded from `node_modules` (not inlined)?

## Starting points

- `_sources/git/nitro-v3`, `_sources/git/nitro-v2`, `_sources/npm/_vercel_nft`

## Answer

- **Nitro v3 production builds bundle almost all dependencies.** A package stays external only if it is in nf3's built-in lists (native and non-bundleable packages, frozen into Nitro's dist) or in `traceDeps`. nf3 traces these packages with `@vercel/nft` into `<serverDir>/node_modules`. `@sentry/node`, OTel and the libraries that OTel patches are not in the lists. `import-in-the-middle`, `require-in-the-middle` and `@sentry/tanstackstart-react` are.
- **Nitro v2 externalizes and traces every importable `node_modules` package** except `externals.inline` and Nitro's runtime dependencies. Dev and prerender externalize without tracing in both versions. `cloudflare-module` bundles everything in both versions.
- **Instrumentation.** On v3, OTel runtime hooks cannot patch the bundled libraries, and a build-time orchestrion transform can. On v2 the reverse is true by default.
- **Source maps.** With the default `sourcemapMinify`, bundled `_libs/*.mjs` chunks (all `node_modules` sources) get `mappings: ""`. Traced packages in `node_modules` get no `.map` files (nft does not copy them; not probed).
- Findings: [research/05-externals-and-tracing.md](../research/05-externals-and-tracing.md)
