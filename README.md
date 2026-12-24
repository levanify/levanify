<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/banner-dark.svg">
  <img src="images/banner-light.svg" alt="Agent Kit. The parts you need to build your own agents, on a server you own." width="100%">
</picture>

Hi, I'm Long, a software engineer in Singapore. I'm building **Agent Kit**: open source building blocks for people who want to make their own AI agents.

An agent needs more than a model. It needs something to run it, a memory, knowledge it can trust, and places to do real work with people. Most of that is locked inside one company's product today. I want you to be able to pick the parts you need, run them on your own server, and change the model whenever you like.

## The kit

| | What it gives your agent |
| --- | --- |
| **[Harness](https://github.com/levanify/agent-harness-sdk)** | Claude, GPT and Gemini in one conversation, each running in its own lab's harness |
| **[Memory](https://github.com/levanify/agent-memory-sdk)** | One memory you own, shared by every AI agent you use |
| **[Brain](https://github.com/levanify/agent-brain-sdk)** | Knowledge your team chooses to feed it, answered with sources |
| **[Office](https://github.com/levanify/agent-office-sdk)** | Spreadsheets, documents and slide decks, edited together with people |
| **[Whiteboard](https://github.com/levanify/agent-whiteboard-sdk)** | Boards with diagrams, sticky notes and charts, drawn together with people |
| **[Tables](https://github.com/levanify/agent-tables-sdk)** | Airtable-style tables, forms, dashboards and workflows |
| **[Sites](https://github.com/levanify/agent-sites-sdk)** | Websites an agent can build and change, each with its own data |

## What they have in common

- **You own it.** Every part runs on your own server, and you keep the data.
- **Built on MCP.** The harness connects to MCP servers and every other part is one, so they work together and with Claude, Codex and others.
- **Use one or all.** Each part is a project of its own. None of them needs the rest.
- **Open source.** Apache 2.0, and MIT for Office.

## Where this is going

You can host every part yourself today. Later I may offer a managed service too, for people who would rather not run servers. All of it is young, so read a project's README before you rely on it.

If you try one, open an issue there and tell me what you were building and what got in your way.
