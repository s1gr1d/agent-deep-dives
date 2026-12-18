# Where can a build tool inject debug IDs and upload source maps in each mode?

Type: research
Mode: AFK
Status: resolved
Blocked by: None
Skills: research, unslop

## Question

Per integration mode: what is the order of Nitro hooks (`build:before`, `rollup:before`, `compiled`, `close`, and v3 equivalents) and Vite hooks (`buildApp`, `writeBundle`, `closeBundle`) during a build? What is the latest point where all final server files exist and will not change again, so that debug IDs can be injected and maps uploaded? Do rolldown and Vite 8 native debug IDs (`output.sourcemapDebugIds`) pass through Nitro, or does Nitro block or override them?

## Answer

- Inject debug IDs inside the bundler run that writes `.output/server` (`renderChunk` to `writeBundle`). Nitro writes no server JS later, but the `vercel` preset copies the server dir in `compiled`, so a later injection or map deletion misses the copies.
- Upload in a Nitro module `compiled` hook. It runs after the preset `compiled` hooks in every mode. In plugin mode, a Vite `buildApp` (`order: "post"`) after `nitro()` is later still.
- Do not use `close` in plugin mode: there `close` runs before `compiled`. Do not use `closeBundle` in Nitro's rollup/rolldown config: in CLI mode Nitro never calls `bundle.close()`.
- v3 hooks: `build:before`, `build:config` (calls the deprecated `rollup:before`), bundler write, `compiled`, `close`. Plugin mode calls `build:before` and `build:config` during Vite config resolution.
- `output.sourcemapDebugIds` passes through Nitro and Vite 8. Nitro's map plugin keeps `debugId`. Native debug IDs add no runtime registry that the SDK reads.

Findings: [../research/07-debug-id-and-upload-points.md](../research/07-debug-id-and-upload-points.md)
