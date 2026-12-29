# Memory for coding agents, by nemu

A shared project memory for Claude Code, Codex, Cursor and any other app that speaks MCP. Your agent
writes down the decisions, the traps and the next step. The next session starts from those notes, on
any computer and in any of those agents.

This repository holds the Claude Code plugin and the setup steps. It is made by the people who build
[nemu](https://nemu.cc/memory).

![Your next coding session already knows where you left off](memory-card.png)

## Set it up

Claude Code, with notes that load by themselves when a session starts:

```bash
npx nemu-cli setup claude
```

Codex, Cursor, VS Code, Gemini CLI, Windsurf, Zed and OpenCode:

```bash
npm i -g nemu-cli
nemu login
nemu setup codex
```

Use `cursor`, `vscode`, `gemini`, `windsurf`, `zed` or `opencode` in place of `codex`.

Claude Code, as a plugin and without installing the CLI:

```
/plugin marketplace add Nemu-Bridge/nemu-memory
/plugin install nemu-memory@nemu-memory
```

Then run `/mcp` and sign in. The plugin has no session hook, so your agent loads the notes when it
calls `context_load`. The CLI setup does that for you.

Any other MCP app: add this address and sign in through your browser.

```
https://app.nemu.cc/api/mcp?toolkits=context
```

## What a note looks like

```
decision/refunds_in_cents
Refunds are stored in cents
Amounts are whole cents everywhere, including the webhook. Rounding happens once, in
lib/refunds/amount.ts.
```

Each note keeps its history, says which agent and computer wrote it, and names the files it depends
on. Another agent can confirm it or object to it.

## What your agent gets

| Tools | What for |
| --- | --- |
| `context_load`, `memory_search`, `memory_read` | Pick up the last handoff and find notes, by words or by meaning |
| `memory_write`, `memory_history`, `memory_restore`, `memory_forget` | Save a note, see its earlier versions, bring one back or drop it |
| `memory_annotate`, `memory_verify` | Check a note against the code and say whether it still holds |
| `agent_send`, `agent_inbox`, `lease_acquire` | Let two agents talk, and claim a file so they do not both edit it |
| `vault_search`, `vault_read`, `vault_write` | Read and write a folder of Markdown notes, including an Obsidian vault |

The full list is in the [MCP docs](https://docs.nemu.cc/memory/mcp).

## Before you choose it

- It is a hosted service with a sign-in, not something you run yourself. The files in this repository
  are open source under MIT. The service is not.
- The Free plan holds 2 projects and 200 notes, with 500 requests a day. [Paid plans](https://nemu.cc/pricing)
  hold more.
- Memory never calls a model and never spends credits. Your own agent does the thinking.
- Vault files are encrypted when stored, but our server holds the keys, because search needs the text.
  A [private vault](https://docs.nemu.cc/memory/private-vaults) is sealed on your computer first, so
  we cannot read that one, and neither can agents in the cloud.
- If you need something that runs only on your own computer, look at an open source memory server
  instead.

## Help

[Docs](https://docs.nemu.cc/memory) and [how your notes are handled](https://docs.nemu.cc/memory/privacy).
For a bug in the plugin, open an issue here.
