```text
               _____   ___    ___________ ________  __    ______
              /  _/ | / / |  / /  _/ ___//  _/ __ )/ /   / ____/
              / //  |/ /| | / // / \__ \ / // __  / /   / __/
            _/ // /|  / | |/ // / ___/ // // /_/ / /___/ /___
           /___/_/ |_/  |___/___//____/___/_____/_____/_____/


    ___    ____  ________  ________________________________  ______  ______
   /   |  / __ \/ ____/ / / /  _/_  __/ ____/ ____/_  __/ / / / __ \/ ____/
  / /| | / /_/ / /   / /_/ // /  / / / __/ / /     / / / / / / /_/ / __/
 / ___ |/ _, _/ /___/ __  // /  / / / /___/ /___  / / / /_/ / _, _/ /___
/_/  |_/_/ |_|\____/_/ /_/___/ /_/ /_____/\____/ /_/  \____/_/ |_/_____/

```

<p align="center"><b>A poetic map of the modern internet.</b><br>For vibecoders, builders, and the curious.</p>

<p align="center">
  <a href="guides/">Guides</a> ·
  <a href="reference/">Reference</a> ·
  <a href="patterns/">Patterns</a> ·
  <a href="stacks/">Stacks</a> ·
  <a href=".agent/">Agent context</a> ·
  <a href="pl/README.md">Po polsku</a>
</p>

---

## What it is

A knowledge base for people who build with AI. It starts with an interactive essay in 13 chapters on how the web works: DNS, APIs, GitHub, containers, databases, servers, serverless, CDNs, MCP and AI. Around the essay sit guides, reference catalogs, patterns and full stack recipes.

Every doc is written for two readers. Humans get Markdown. Coding agents get structured YAML in `.agent/`.

## Why

Vibecoding works better when you know what the AI is wiring together. This repo explains the pieces, then gives you defaults you can copy: which stack, which tool, which prompt pattern.

## Quick start

Read the essay: open `index.html` in a browser.

Or run the local server (needs [Bun](https://bun.com)):

```bash
bun install
bun run dev    # serves on http://localhost:3000
```

Then pick a path:

| You want to | Start with |
| --- | --- |
| Learn the core loop | [`guides/vibecoding-playbook.md`](guides/vibecoding-playbook.md) |
| Pick a stack | [`guides/stack-selection.md`](guides/stack-selection.md) |
| Understand MCP | [`guides/mcp-ecosystem.md`](guides/mcp-ecosystem.md) |
| Build with agents | [`guides/agent-workflows.md`](guides/agent-workflows.md) |
| Compare coding tools | [`guides/ai-coding-tools.md`](guides/ai-coding-tools.md) |
| Write a `CLAUDE.md` | [`patterns/claude-md.md`](patterns/claude-md.md) |

## Polish version

The full set exists in Polish: the essay plus 16 guides, translated and re-checked against official sources on 7 Nov 2026. Files live in [`pl/`](pl/README.md). The interactive version lives at **[tukamil.com/niewidzialna-architektura](https://tukamil.com/niewidzialna-architektura/)**.

Po polsku: zacznij od [eseju](pl/esej.md) albo [MCP po polsku](pl/mcp.md).

## Structure

```text
invisible-architecture/
├── index.html      interactive essay, 13 chapters
├── guides/         methodology and workflows
├── reference/      catalogs: services, AI providers, MCP, frameworks, vector DBs
├── patterns/       CLAUDE.md, scaffolding, prompts, debugging with AI
├── stacks/         blueprints: solo SaaS, AI app, static site, API service
├── pl/             Polish edition
├── .agent/         machine-readable context for coding agents
├── AGENTS.md       instructions for agents working on this repo
└── CLAUDE.md       one line: @AGENTS.md
```

## For AI agents

The repo follows the [AGENTS.md](https://agents.md/) standard. `CLAUDE.md` holds one line, `@AGENTS.md`. Background: [`patterns/claude-md.md`](patterns/claude-md.md#agentsmd-one-file-for-every-agent).

Load `.agent/vibecoding-rules.md` first, then only the YAML files the task needs. Details in [`.agent/README.md`](.agent/README.md).

## In practice: Agencja Agentów

The same method runs [Agencja Agentów](https://www.cyfrowypomocnik.com/#agenci): ready-made Claude agents for small businesses, installed into a private company folder on GitHub. Agents write drafts. A human sends. Walkthrough in Polish: [Jak to robię u siebie](https://tukamil.com/niewidzialna-architektura/jak-to-robie/#agencja-agentow-ta-sama-metoda-u-klientow).

## Contributing

PRs welcome. Keep the style: concise, technical, no fluff. Facts about tools and models need an official source link. Prose goes in `guides/` or `patterns/`. Structured data goes in `.agent/`.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Share and adapt it, also commercially, as long as you credit the source.

## Author

[github.com/exhuman777](https://github.com/exhuman777)
