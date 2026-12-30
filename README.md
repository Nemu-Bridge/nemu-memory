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

## Benchmarks

Public tests of long-term memory, run in November 2026. We ran them ourselves.

| Test | Questions | Release build, 25 November | Test build, 23 November |
| --- | --- | --- | --- |
| LongMemEval (S), % judged correct | 500 | **92.9** | 93.2 |
| LoCoMo, categories 1 to 4, % judged correct | 1,540 | **88.2** | 89.4 |
| BEAM 1M, nugget score out of 100 | 700 | not run | 68.8 |
| BEAM 100K, nugget score out of 100 | 200 of 400 | not run | 74.4 |

**Release build** is the search we prepared for release. Each score is the average of two runs (92.2 and
93.6, 88.0 and 88.4). **Test build** is experimental ranking that we tried and did not ship, so those
scores show what we measured in testing, not what you get today.

How it was run: the conversations were saved as notes, each question was one memory search, and the
answering model saw at most 20,000 characters of what came back. Claude Haiku 5.5 answered and
gpt-6-luna-low judged.

What to know before you compare:

- We improved the search using parts of LongMemEval, LoCoMo and BEAM 100K, so those are not a blind
  check. BEAM 1M was never used for tuning.
- For LongMemEval, the notes were labelled with who said what. Without those labels the release build
  scored 88.4.
- On BEAM 1M, following preferences (86.1) and instructions (85.7) went best. Putting events in order
  (42.6) and questions about time (49.2) went worst.
- The search has changed since, and we have not scored it again. The raw results are not published.
- Other tools publish scores from other models and judges, so the numbers do not line up side by side.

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
