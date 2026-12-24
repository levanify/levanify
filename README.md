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
| **[Office](https://github.com/levanify/agent-office-sdk)** | Spreadsheets, documents, slide decks and, as a preview, PDFs, edited together with people |
| **[Whiteboard](https://github.com/levanify/agent-whiteboard-sdk)** | Boards with diagrams, sticky notes, mind maps and charts, drawn together with people |
| **[Tables](https://github.com/levanify/agent-tables-sdk)** | Airtable-style tables, forms, dashboards and workflows |
| **[Sites](https://github.com/levanify/agent-sites-sdk)** | Websites an agent can build and change, each with its own data |
| **[Access](https://github.com/levanify/agent-access-sdk)** | One sign-in, one list of people and one way to share, for every product you build with the kit |

## What's new

December 2026:

- **Access** is new. Sign-in, organizations, sharing, credits and an admin portal in one place. It is early, and the other parts do not use it yet.
- **[Memory 0.4](https://github.com/levanify/agent-memory-sdk/releases/tag/v0.4.0)** shows an agent more of what an answer rests on, and can rerank results with a small model on your own computer.
- **[Office beta 4](https://github.com/levanify/agent-office-sdk/releases/tag/v0.1.0-beta.4)** edits ordinary PDFs, as a preview. Boards and tables moved out into Whiteboard and Tables.
- **[Whiteboard 0.2](https://github.com/levanify/agent-whiteboard-sdk/releases/tag/v0.2.0)** adds more than 150 shapes, tables with formulas, kanbans, mind maps and templates.
- **[Tables 0.3](https://github.com/levanify/agent-tables-sdk/releases/tag/v0.3.0)** lets agents copy, rename and restore whole bases. Version 0.2 brought shared views, permissions for tables and fields, and eight languages.
- **Brain** scored 90.6 on 350 questions of a public search test it was not tuned on. The best published score is 96.9. [How it was measured](https://github.com/levanify/agent-brain-sdk/tree/main/evals/enterprise).
- **Harness** has a [workbench](https://github.com/levanify/agent-harness-sdk/tree/main/examples/workbench): one example app on Office, Sites, Memory and Brain.
- **[Sites](https://github.com/levanify/agent-sites-sdk/blob/main/docs/self-hosting.md)** runs in Docker, and has setups for Cloudflare, AWS and Azure that have not run on a real account yet. A site can move to another server with all its data.

## What they have in common

- **You own it.** Every part runs on your own server, and you keep the data.
- **Built on MCP.** The harness connects to MCP servers, and the parts that hold your work and knowledge each are one. So they work together, and with Claude, Codex and others. Access lets people decide what their agents may do.
- **Use one or all.** Each part is a project of its own. None of them needs the rest.
- **Open source.** Apache 2.0, and MIT for Office.

## Where this is going

You can host every part yourself today. Later I may offer a managed service too, for people who would rather not run servers. All of it is young, so read a project's README before you rely on it.

If you try one, open an issue there and tell me what you were building and what got in your way.
