# How does Nitro v3 turn a config into .output?

Type: research
Mode: AFK
Status: resolved
Blocked by: None
Skills: research, unslop

## Question

How does Nitro v3 go from a resolved config to `.output`? Describe the stages, the builders (rollup, rolldown, vite) and how one is selected, the virtual modules, how a preset is resolved and applied, and the final output layout (`server/`, `public/`, `nitro.json`, chunk names).

## Starting points

- `~/Documents/DEV/nitro-probes/_sources/git/nitro-v3` (`src/build/`, `src/presets/`, `docs/`)
- https://nitro.build/docs/cli#nitro-build

## Answer

`nitro build` runs four stages: `createNitro` (c12 config with the preset as a lower layer, then resolvers), `prepare` (cleans the output dirs), public assets and prerender, then `build()`. Each builder calls `build:before`, makes its config, calls `build:config`, bundles the preset runtime entry to `output.serverDir/index.mjs`, writes `nitro.json` and calls `compiled`. Preset post-steps run in `compiled`.
The builder is the `builder` option or `NITRO_BUILDER`, else `vite` when `vite.config` contains `nitro(`, else `rolldown`, which Nitro takes from the user project. The vite builder changes the order: `compiled` runs after `nitro.close()` and before `nitro.json` is written.
User code enters through `#nitro/virtual/*` modules. Chunks go to `_libs/`, `_routes/`, `_chunks/` and other `_` folders, with no hashes. `sourcemap` defaults to `false`, and `nitro:sourcemap` strips `sourcesContent`.
Details: [research/01-nitro-v3-build-pipeline.md](../research/01-nitro-v3-build-pipeline.md)
