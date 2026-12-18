# In what order does code run in the built server output?

Type: research
Mode: AFK
Status: resolved
Blocked by: 12
Skills: research, unslop

## Question

Run the `node-server` outputs of the standalone probes and log the load order. What runs first: `#nitro/virtual/polyfills`, `_libs/*` chunks, externals, global middleware, runtime plugins? Does an entry wrapper (replace `nitro.options.entry` in `build:before`, then `import()` the server after init) come before the dependencies? Does `strictExecutionOrder` change the order? Research 08 has the claims.

## Answer

Probed in `~/Documents/DEV/nitro-probes/order-v3-cli`, `order-v3-vite8` and `order-v2-cli` (23 runs, Node 24.22.3). The v3 order is: ESM `_libs/*` chunks and externals, then the entry chunk (`polyfills`, global middleware with its bundled CJS packages, plugin modules), then the plugin functions, then listen. Lazy routes and the `ssr` service load on the first request. So a `polyfills` init runs after every bundled ESM library and every external. A static wrapper does not change this.

Only `node --import` and a dynamic entry wrapper (`build:before` sets `nitro.options.entry`, init, then `await import()`) run init before all dependency code and let an ESM loader hook see ESM externals. Both work in CLI mode and plugin mode. A package init module in `polyfills`, or a banner import, runs before the libraries, but ESM externals are already loaded. `strictExecutionOrder: true` passes through `rolldownConfig`. It orders bundled ESM after init, leaves externals first, changes the middleware and plugin order, and adds about 9% to the output size. v2 drops a polyfill init without `moduleSideEffects`.

Findings: [research/21-execution-order.md](../research/21-execution-order.md)
