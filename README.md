# agent-deep-dives

Deep dives on technical topics and framework internals. An AI agent researches and writes each deep dive with the `wayfinder` and `research` skills from [mattpocock/skills](https://github.com/mattpocock/skills). Each topic has one wayfinder map, and the map links to the tickets and research notes for that topic. [AGENTS.md](AGENTS.md) tells where the files go.

> **Note:** An AI agent wrote all content in this repo. A human did not check each claim. Before you use a claim, follow its source link.

## Index

<!-- Newest first. One line per deep dive. Format: see AGENTS.md. -->

- [Nitro build side](deep-dives/nitro-build/map.md) (2026-12-18): how Nitro v3 and v2 build in CLI, plugin and embedded mode, standalone and inside Nuxt, SolidStart and TanStack Start, with a focus on source maps and a ranked list of Sentry SDK implications.

## Related approaches

- [simonw/research](https://github.com/simonw/research): one folder per agent-run research project. This repo uses the same idea, with one `deep-dives/<topic>/` folder and one wayfinder map for each topic.
- [Simon Willison: async code research](https://simonwillison.net/2025/Nov/6/async-code-research/): the write-up of that workflow, with a dedicated repo where agents do the research. This repo follows that workflow, but gives each topic a map of decision tickets.
- [Karpathy's LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): an agent keeps an interlinked markdown wiki up to date. Here, each deep dive is self-contained, and the agent does not keep links between topics.
- [GBrain](https://github.com/garrytan/gbrain): markdown in git as the memory of an agent. This repo also keeps agent output as markdown in git, but for people to read, not as agent memory.
- [jbranchaud/til](https://github.com/jbranchaud/til): the original repo of short notes, with an index in the README. This repo uses the same README index, but the entries are long and an agent writes them.
