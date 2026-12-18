# 24: Why do SolidStart 2 final server maps lose the original sources?

Ticket: [24-solidstart2-map-chain](../issues/24-solidstart2-map-chain.md)

## Scope and method

- Probe: `$P/ss2-mapchain/` (`$P` = `~/Documents/DEV/nitro-probes`), a copy of `$P/solidstart2` with the same `src/` and the same pinned versions (`@solidjs/start` 2.2.5, `vite-plugin-solid` 2.11.17, `nitro` 3.0.261211-rc, `vite` 8.4.4, rolldown 1.5.0, `@babel/core` 7.29.20). Nitro `sourcemap: true`, preset `node-server`. I did not change `$P/solidstart2`. Commands and variants: `$P/ss2-mapchain/README.md`.
- Hook logger: `$P/ss2-mapchain/debug/mapchain-debug.mjs` wraps the `load` and `transform` hooks of every Vite plugin and of every Nitro rolldown plugin. For each `src/` or `vite/services/ssr/` id, it logs the environment, the plugin, and a summary of the returned map (`outputs/<variant>/mapchain.log`).
- Frame check: `debug/check.mjs` maps each `new Error("probe` in the final `_ssr/*.mjs` chunks and in the `ssr` service files with `@jridgewell/trace-mapping` (`outputs/<variant>/check.txt`). Runtime check: `node --enable-source-maps` (`outputs/<variant>/runtime-enable-source-maps.log`).
- Comparison: `$P/ss2-mapchain-tanstack/`, a copy of `$P/tanstack-start` with the same logger.
- Positions: line 1-based, column 0-based (trace-mapping style).

## Short answer

- The `ssr` service maps are correct. The chain breaks in the `nitro` environment, at the `solid` plugin (`vite-plugin-solid`).
- SolidStart registers `.js` as a Solid extension, so `vite-plugin-solid` runs Babel again on the compiled service files `node_modules/.nitro/vite/services/ssr/*.js`.
- Babel has `inputSourceMap` on by default. It finds the `//# sourceMappingURL=` comment in the service file, reads the `.map` from disk, and returns a map that already points to `src/`.
- Nitro's `nitro:service-sourcemap` has already given rolldown the same service map in `load`. Rolldown treats each transform map as a map to the code of the step before. So it applies the service map two times. Positions land on wrong lines (`boom.ts:1:0`, not `2:8`) or in `node_modules` code. Nitro's `sourcemapMinify` then empties the `ssr.mjs` map, because only `node_modules` sources remain.
- Root cause: `vite-plugin-solid` 2.11.17 does not set `inputSourceMap: false` for Babel (`dist/esm/index.mjs:442-454`). Its transform map breaks the plugin map contract. SolidStart 2.2.5 makes the bug visible: it passes `.js` to the plugin and does not limit the plugin to its own environments (`dist/config/index.js:312-316`). Nitro has no bug, but it could prevent the effect with one line.
- Workarounds, all tested: user config `solidStart({ solid: { babel: { inputSourceMap: false } } })` or `solidStart({ solid: { exclude: [/\/vite\/services\//] } })`, or an SDK Vite plugin that removes the `//# sourceMappingURL=` comment from service files in the `nitro` environment before `solid` runs. Each one gives correct frames.
- TanStack Start works because no plugin transforms the service files in the `nitro` environment. Only Nitro's `load` hook touches them.

## Findings

### 1. The `ssr` service build is correct; the chain breaks in the `nitro` environment

Claim: every map up to the end of the `ssr` environment points to the correct `src/` line. The wrong result appears only in the `nitro` output.

Evidence (`$P/ss2-mapchain/outputs/baseline/check.txt`):

| file | frame | maps to |
| --- | --- | --- |
| service `vite/services/ssr/_build/assets/boom-DOpnQHzD.js` | `3:7` | `src/routes/api/boom.ts?pick=GET&lang.ts:2:8` (correct) |
| service `vite/services/ssr/index.js` (59 sources, 3 in `src/`) | `7887:7` | `src/lib/boom.ts:4:8` (correct) |
| final `.output/server/_ssr/boom-DOpnQHzD.mjs` | `3:7` | `boom.ts?pick=GET&lang.ts:1:0` (one line too early) |
| final `.output/server/_ssr/ssr.mjs` (13 sources, 0 in `src/`, `mappings: ""`) | `7475:7` | no mapping |

`node --enable-source-maps` gives the same result: `GET (.../src/routes/api/boom.ts:1:1)` and `boomServerFn (.../.output/server/_ssr/ssr.mjs:7475:8)` (`outputs/baseline/runtime-enable-source-maps.log`). In the `ssr` environment, the logger shows correct maps from all SolidStart transforms. Two `solid-lazy-css` transforms return `map: null`, but the service maps are still correct, so they are not the cause.

Sentry relevance: uploading the service maps does not help. The deployed files are the `nitro` output, and only its maps are wrong.

### 2. `vite-plugin-solid` transforms the service files a second time in the `nitro` environment

Claim: in the `nitro` environment, the plugin named `solid` returns new code and a new map for each `ssr` service file, after `nitro:service-sourcemap` loads it.

Evidence: `outputs/baseline/mapchain.log`, lines with `"env":"nitro"`:

- `load` `nitro:service-sourcemap` `vite/services/ssr/index.js`: code 288831 chars, map with 59 sources.
- `transform` `solid` same id: code 304923 chars, map with 59 sources (the original `src/` and `node_modules` paths, not the service file).
- The same pair for `_build/assets/boom-DOpnQHzD.js` and `_build/assets/index-B3kjX8xo.js`.
- Babel prints the code again. The code changes in small ways, for example `details?.cause?.status` becomes `(details?.cause)?.status` (`diff outputs/baseline/output/server/_ssr/ssr.mjs outputs/exclude-services/output/server/_ssr/ssr.mjs`).

Why the plugin runs on `.js` files:

- `vite-plugin-solid` transforms an id only if it ends in `.[mc]?[tj]sx` or in one of `options.extensions` (`$P/ss2-mapchain/node_modules/.pnpm/vite-plugin-solid@2.11.17_solid-js@1.9.21_vite@8.4.4/node_modules/vite-plugin-solid/dist/esm/index.mjs:383-389`). Its `include`/`exclude` filter has no default (`:124`).
- SolidStart passes `extensions: [".js", ".jsx", ".ts", ".tsx"]` (`$P/_sources/npm/_solidjs_start_2.2.5/package/dist/config/index.js:66`, `:312-316`, `dist/config/constants.js:1`).
- SolidStart adds the `solid` plugin without `applyToEnvironment`, so it runs in every environment, also in `nitro` (`dist/config/index.js:312-316`; no `applyToEnvironment` in that file). The plugin is `enforce: 'pre'` (`index.mjs:140`).

Sentry relevance: any Vite plugin that applies to all environments and accepts `.js` ids processes Nitro's service output again. A Sentry plugin must check this for its own transforms in plugin mode.

### 3. Babel reads the service map from disk and returns a map that is already joined

Claim: `vite-plugin-solid` 2.11.17 calls Babel with `sourceMaps: true` and without `inputSourceMap: false`. Babel then loads the map that the file's `//# sourceMappingURL=` comment names. The returned map points to `src/`, not to the code that the transform received.

Evidence:

- Plugin options: `index.mjs:442-454` (`filename: id`, `sourceMaps: true`, no `inputSourceMap`), call at `:473`.
- Babel: if `inputSourceMap !== false`, `normalize-file.js` reads an inline map, else the external map file from the comment, relative to `filename` (`$P/ss2-mapchain/node_modules/.pnpm/@babel+core@7.29.20/node_modules/@babel/core/lib/transformation/normalize-file.js:54-80`).
- Every service file ends with `//# sourceMappingURL=<name>.js.map` (`tail` of `vite/services/ssr/index.js`). Nitro's load hook returns the file code with this comment (`$P/_sources/git/nitro-v3/src/build/plugins/service-sourcemap.ts:22`, rc dist `$P/_sources/npm/nitro_3.0.261211-rc/package/dist/_build/common.mjs:17723-17735`).
- Direct test, `debug/babel-input-map.mjs` on the service `boom-DOpnQHzD.js`:
  - default: `sources = ["../../../../../../../src/routes/api/boom.ts?pick=GET&lang.ts"]`, `mappings = ;AAAA,SAAgBA,IAAA,EAAM;EACpB,...`
  - `inputSourceMap: false`: `sources = ["<root>/node_modules/.nitro/vite/services/ssr/_build/assets/boom-DOpnQHzD.js"]`
- Rollup's plugin docs say a transform must return a map for its own change ("If a plugin transforms source code, it should generate a sourcemap", "you can preserve existing sourcemaps by returning `null`"): https://rollupjs.org/plugin-development/#source-code-transformations. A map that already includes earlier steps is outside this contract.

Sentry relevance: this is the defect. It is in `vite-plugin-solid`, not in Nitro or rolldown.

### 4. Rolldown applies the service map two times, which explains the exact wrong positions

Claim: rolldown joins the `load` map and the `transform` map by position and does not look at `sources`. The Babel map already points to `src/` positions. Rolldown looks up those positions again in the service map, as if they were positions in the service file.

Evidence, `boom` chunk:

- Babel output line 3 (`throw new Error(...)`) maps to `src/.../boom.ts` line 2, column 8 (Babel map, finding 3).
- Rolldown then looks up line 2, column 8 in the service map. Line 2 of the service file is `function GET() {`, and its only segment up to column 9 maps to `boom.ts:1:0` (service map `;AAAA,SAAgBA,...`).
- Result `boom.ts:1:0` equals the final frame in finding 1.
- For `ssr.mjs`, the second lookup lands on other lines of the 7900-line service file. Those lines belong to `node_modules` code or have no segment. Only 13 `node_modules` sources remain, so Nitro's `sourcemapMinify` step empties `mappings` (research 04, research 14 finding 10).

I did not read the rolldown Rust source. This finding comes from the positions, and finding 5 confirms it: without the second Babel input map, the chain is correct.

Sentry relevance: the wrong frames look plausible (correct file, wrong line). A Sentry check that only tests "does `sources` contain `src/`" does not find the `boom.ts` case.

### 5. Three workarounds fix the chain; each one is tested

Claim: each change below gives correct final maps and correct Node frames.

Evidence (`outputs/<variant>/check.txt`):

| variant | change | final `boom-*.mjs:3:7` | final `ssr.mjs:7475:7` | `ssr.mjs.map` sources |
| --- | --- | --- | --- | --- |
| `baseline` | none | `boom.ts:1:0` | no mapping | 13, `mappings: ""` |
| `input-sourcemap-false` | `solidStart({ solid: { babel: { inputSourceMap: false } } })` | `boom.ts:2:8` | `src/lib/boom.ts:4:8` | 57 |
| `exclude-services` | `solidStart({ solid: { exclude: [/\/vite\/services\//] } })` | `boom.ts:2:8` | `src/lib/boom.ts:4:8` | 57 |
| `strip-comment` | SDK-style plugin, SolidStart options unchanged | `boom.ts:2:8` | `src/lib/boom.ts:4:8` | 57 |

- `input-sourcemap-false`: `solid` still transforms the service files, but returns a map to the service file. `start.solid.babel` reaches Babel through `mergeAndConcat` (`index.mjs:463-471`).
- `exclude-services`: `solid` does not run on the service files (0 `solid` transforms in the `nitro` environment). The final code is then the code without the second Babel print. The regex matches Nitro's default `buildDir` (`node_modules/.nitro/vite/services`).
- `strip-comment` (`debug/strip-service-map-comment.mjs`): a plugin with `applyToEnvironment: env => env.name === 'nitro'` and `transform: { order: 'pre', filter: { id: /\/vite\/services\// } }` removes the trailing `//# sourceMappingURL=` line and returns `map: null`. `order: 'pre'` is necessary: `solid` is `enforce: 'pre'` and comes first in the user's plugin array, so `enforce: 'pre'` alone ran too late (first attempt, no effect).
- Node, `strip-comment`: `boomServerFn (.../src/lib/boom.ts:4:9)` and `GET (.../src/routes/api/boom.ts:2:9)` (`outputs/strip-comment/runtime-enable-source-maps.log`).

Two upstream fixes follow from this. They are not built:

- `vite-plugin-solid`: set `inputSourceMap: false` in the Babel options (`index.mjs:442-454`). Main (`3.0.0-next`, `src/index.ts` at `cbc6ce2`, copy in `$P/ss2-mapchain/debug/`) also has no `inputSourceMap` in its `babelBaseOptions` (`:3027`, `:3193`). I did not test 3.0.0-next.
- Nitro: return the service code without the `//# sourceMappingURL=` line in `nitro:service-sourcemap` (`service-sourcemap.ts:22`). This has the same effect as `strip-comment`, and it protects against any Babel-based plugin in the `nitro` environment.
- SolidStart: limit the `solid` plugin to the `client` and `ssr` environments. This also removes the second Babel pass over the whole server bundle.

Sentry relevance: `sentrySolidStart()` (`packages/solidstart/src/vite/sentrySolidStart.ts:50`) returns Vite plugins, so the SDK can add the `strip-comment` plugin when Nitro server maps are on. It needs no change to the user's `solidStart()` options. The user-side `exclude` option is a docs-only fix.

### 6. TanStack Start has no second transform of the service files

Claim: in TanStack Start, only `nitro:service-sourcemap` returns code for the service files in the `nitro` environment.

Evidence: `$P/ss2-mapchain-tanstack/mapchain.log`: 6 `load` entries from `nitro:service-sourcemap` (`index.js`, `assets/boom-*.js`, `assets/router-*.js`, and others), 0 `transform` entries for `vite/services/` ids. `@vitejs/plugin-react` 6.3.1 and the TanStack plugins do not transform these `.js` files.

Sentry relevance: one Nitro plugin-mode implementation works for TanStack Start without a workaround. SolidStart 2 needs the extra step from finding 5 until `vite-plugin-solid` or Nitro has a fix.

## Open questions / new question candidates

- Does `vite-plugin-solid` 3.0.0-next (or the oxc compiler path on main) still transform `.js` service files in the `nitro` environment, and does it still read input maps?
- Other Vite plugins in the `nitro` environment that use Babel on `.js` (for example a user Babel plugin, or Sentry's own component annotation) can cause the same double join. Does any Sentry Vite plugin transform `.js` in every environment?
- Does the same double join occur in `vite dev` with SolidStart 2 (Nitro adds `nitro:service-sourcemap` only for builds)?
- SolidStart 2 without Nitro (`dist/server` is final): no second bundle, so probably correct. Not tested.
