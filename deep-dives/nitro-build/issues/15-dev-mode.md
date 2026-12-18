# How does dev mode load server code and source maps in Nitro v3?

Type: research
Mode: AFK
Status: resolved
Blocked by: 14
Skills: research, unslop

## Question

Light pass. In Nitro v3 dev (CLI mode and plugin mode), where does server code run (Vite environment runner, worker, separate process)? How are stack traces mapped in dev? How does Nitro v2 dev differ? Note only what affects a build tool or error stack traces.

## Answer

- In v3 `nitro dev`, v3 `vite dev` and v2 `nitropack dev`, server code runs in a `node:worker_threads` Worker inside the dev process (v3: env-runner `node-worker`, selectable with `devServer.runner`).
- `nitro dev` runs one rolldown bundle, `node_modules/.nitro/dev/index.mjs` (+ map). v2 runs `.nitro/dev/index.mjs`. Plugin mode writes no server bundle: a Vite `ModuleRunner` runs transformed modules, and no chunk hooks or `compiled` fire.
- `error.stack` at the `error` hook: plugin mode shows the original file and line, because Vite overrides `Error.prepareStackTrace`. Both CLI modes show bundle frames. Nitro never enables Node source maps. `NODE_OPTIONS=--enable-source-maps` reaches the worker and fixes it.
- The v3 `nitro dev` bundle path contains `node_modules/`, so Sentry marks every raw app frame `in_app: false`.
- The v3 and v2 dev error handlers overwrite `error.stack` with mapped frames after the `error` hook. The v2 string is malformed.
- Details: [research/15-dev-mode.md](../research/15-dev-mode.md).
