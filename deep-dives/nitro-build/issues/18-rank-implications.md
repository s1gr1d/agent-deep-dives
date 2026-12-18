# Which SDK implications matter most?

Type: grilling
Mode: HITL
Status: resolved
Blocked by: 17
Skills: grilling, domain-modeling, unslop

## Question

Go through the candidate SDK implications with the user. Decide for each one: keep, merge or drop, and its rank. The result is the ranked list for the reference.

## Answer

Ranked list: [research/18-ranked-implications.md](../research/18-ranked-implications.md). The user confirmed it on 2026-12-17.

- 34 entries in four tiers: 5 in P0, 12 in P1, 13 in P2, 4 in P3. One entry is one fix with one "done" state. Four candidates are merged (I7 into I1, I38 into I2, I12 and I13 into I11). None is dropped.
- Criteria, in order: harm (breaks the app, then data leak, then wrong data, then missing data, then noise), reach (default setup, then opt-in, then deprecated or maintenance), silence. Low confidence does not lower the rank; a "Verify first" line names the open check. Maintenance stacks and deprecated options are capped at P2 (one exception: I25).
- P0: I32 (init runs in the prerender build), I1 (Vite plugin injects debug IDs into the Nitro service), I2 (SolidStart 2 stale debug ID wins), I5 (Nitro 2 Wrangler re-bundle on Cloudflare), I24 (`--import` init needs `node_modules`).
- A "Shared fixes" section maps the six cross-cutting patterns to entries, as input for the architecture follow-up effort.
