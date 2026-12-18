# Write the Nitro build-side reference

Type: task
Mode: AFK
Status: resolved
Blocked by: 18
Skills: technical-writing, unslop

## Question

Write the synthesis: [nitro-build-reference.md](../nitro-build-reference.md). It explains how Nitro builds (v3 first, v2 deltas), the three integration modes and when the difference matters, source maps and debug IDs, externals, presets, host framework handoffs, and ends with the ranked SDK implications. It links the research files for detail. Local only, do not publish.

## Answer

Reference: [nitro-build-reference.md](../nitro-build-reference.md) (625 lines, local only).

- It covers the v3 build pipeline and hooks, the integration modes and builders, the Vite Environment API, source maps and debug IDs (with the hard requirement on map deletion), dependencies and init order, the three presets, the host handoffs (Nuxt 4 and 5, SolidStart 1 and 2, TanStack Start), dev mode and prerender. Each section has v2 deltas and links its research files.
- It ends with the 34 ranked SDK implications in short tables per tier (links into research 18), the shared fixes, the open questions, and a table of claims that later research files corrected.
