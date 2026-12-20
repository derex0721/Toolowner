---
name: toolowner-docs
description: Look up Toolowner product facts, limits, plans, security boundaries and Remote MCP setup from its official machine-readable docs. Use when a task asks what Toolowner does, what it stores or sends, or how to connect an agent to it.
---

# Toolowner docs

Read the official text files before anything else. Do not crawl HTML pages.

| Need | Read |
| --- | --- |
| Short overview and page index | https://toolowner.com/llms.txt |
| Full specification with every boundary | https://toolowner.com/llms-full.txt |
| Connect an agent to Remote MCP | `docs/setup/remote-mcp.md` in this repository |
| Run the local `toolowner` command | the `toolowner-cli` skill |

## Rules

1. Start with `llms.txt`. Open `llms-full.txt` only when it does not answer the question.
2. Quote limits, plans and security claims as written there, with their boundary (for example Beta). If the files do not say, answer that they do not say; do not guess.
3. Remote MCP: the endpoint URL is personal and shown only in the person's own Toolowner settings. Use the `<ENDPOINT>` and `<TOKEN>` placeholders from `docs/setup/remote-mcp.md`. Never invent an address, and never ask for a token in chat.
4. Fall back to https://toolowner.com/docs/ (Traditional Chinese) only for a task the two files do not cover.
