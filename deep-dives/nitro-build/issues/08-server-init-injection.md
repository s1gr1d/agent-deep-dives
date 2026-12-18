# How can a build make Sentry init load first on the server, per mode and preset?

Type: research
Mode: AFK
Status: resolved
Blocked by: None
Skills: research, unslop

## Question

What are the ways to run code before the server app code loads, per integration mode and preset: `node --import`, Nitro runtime plugins, entry wrapping, banners/intro, a separate init file in `.output`? What does the `.output/server/index.mjs` entry look like, and what loads before what? Which options does the build decide, and which does the deploy platform decide (for example Vercel and Cloudflare cannot take `--import`)?

Runtime instrumentation behavior after init is out of scope.

## Answer

Nitro v3 has five build-side ways to run code early. From earliest to latest: `node --import` of an emitted file (`node-server` only, the user's start command), a static import at the top of `index.mjs` (banner or a wrapper entry with `import()`), the `polyfills` option (the first import of every preset entry, in CLI and plugin mode), plugin module top-level code, then plugin functions in `useNitroApp()`.
Plugin modules evaluate after the server entry, global middleware and the error handler. Lazy routes and the Vite `ssr` service load after plugins.
A module can wrap the entry by replacing `nitro.options.entry` with a virtual module in `build:before`, as the Cloudflare preset does.
Rolldown runs `_libs/*` chunks and externals before entry-chunk code (`strictExecutionOrder` is off). So only `--import` or an `import()` wrapper reliably come before dependencies. Probes must confirm this.
Vercel and Cloudflare give no start command. `NODE_OPTIONS=--import` on Vercel is unverified.
Details: [research/08-server-init-injection.md](../research/08-server-init-injection.md)
