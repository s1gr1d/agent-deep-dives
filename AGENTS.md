# AGENTS.md

This repo holds deep dives on technical topics and framework internals. An agent researches and writes each deep dive with the `wayfinder` and `research` skills from [mattpocock/skills](https://github.com/mattpocock/skills). Each topic has one wayfinder map.

## Topic names

Give each topic a kebab-case slug, for example `react-fiber-scheduler`. The slug is the folder name under `deep-dives/`.

## Agent skills

### Issue tracker

Local markdown, from the `issue-tracker-local.md` template of `setup-matt-pocock-skills`. There is no remote tracker.
Commit all files under `deep-dives/`.

| Item                            | Path                                                                          |
|---------------------------------|-------------------------------------------------------------------------------|
| Map (the `wayfinder:map` issue) | `deep-dives/<topic>/map.md`                                                   |
| Ticket                          | `deep-dives/<topic>/issues/NN-<slug>.md`, numbered from `01`                  |
| Research findings               | `deep-dives/<topic>/research/NN-<slug>.md`, where `NN` is the research ticket |

### Wayfinding operations

- **Ticket file**: a `Type:` line (`research`, `prototype`, `grilling` or `task`), a `Status:` line (`open`, `claimed` or `resolved`) and a `Blocked by: NN, NN` line at the top. The question goes under `## Question`.
- **Frontier**: the files in `issues/` with `Status: open` whose `Blocked by` tickets are all `resolved`. The lowest number goes first.
- **Claim**: set `Status: claimed` and save before you do work.
- **Resolve**: add the answer under `## Answer`, set `Status: resolved`, then add a gist and a link under `## Decisions so far` in `map.md`.
- **Out of scope**: set `Status: resolved` and add one line under `## Out of scope` in `map.md`.
- **Comments**: add them under `## Comments` at the bottom of the file.

### Research output

Wayfinder starts one `research` subagent for each research ticket, on a `research/<topic>-NN-<slug>` branch. The subagent does the research itself and does not start another agent. It writes one file to `deep-dives/<topic>/research/NN-<slug>.md`, and the ticket's `## Answer` links to that file. Merge the branch into `main`. Do not delete it before the merge: the findings are part of the deep dive, and a deleted branch breaks the link in the ticket.

## README index

Each new deep dive adds its line to `## Index` in `README.md`, in the same commit that adds its map. Put the newest line at the top:

```markdown
- [<Title>](deep-dives/<topic>/map.md) (YYYY-MM-DD): <one-sentence summary>.
```
