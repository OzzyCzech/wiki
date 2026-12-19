---
title: Claude Code
description: AI coding agent by Anthropic — commands, skills, plugins, persistent context, and settings.
created: 2025-01-01
updated: 2026-12-19
sidebar:
  order: 1
---

[Claude Code](https://claude.ai/code/) is an AI coding agent by Anthropic. This page is a practical reference for commands, skills, persistent context, and settings. Availability depends on your installed version, account, and platform; type `/` to see your session’s commands.

## Commands

Built-in commands control the session. Skills use prompts to guide Claude through a workflow; both appear in the `/` menu.

| Command | Description |
| --- | --- |
| `/help` | Show help |
| `/compact` | Summarize the conversation to free context |
| `/clear` | Start a new conversation; the old one remains resumable |
| `/resume` | Continue an earlier session |
| `/model` | Select a model |
| `/context` | Inspect context usage and loaded instructions |
| `/memory` | Manage instructions and auto memory |
| `/config` | Change preferences |
| `/permissions` | Inspect and change permission rules |
| `/usage` | Show usage and limits |
| `/fast` | Toggle fast mode when available |
| `/plugin` | Manage plugins |
| `/schedule` | Manage cloud scheduled tasks (formerly routines) |

## Skills

Skills are instruction packages with a `SKILL.md` entry point, optionally accompanied by scripts and reference files. Invoke them with `/<skill-name>`; Claude can also load eligible skills automatically. Personal skills live in `~/.claude/skills/<name>/SKILL.md`, project skills in `.claude/skills/<name>/SKILL.md`.

| Bundled skill | Description |
| --- | --- |
| `/code-review` | Review changes for correctness bugs; alias `/review` |
| `/simplify` | Find and apply cleanup improvements |
| `/loop` | Repeat a prompt while the session stays open |
| `/claude-api` | Load guidance for Claude API projects |
| `/update-config` | Edit settings from a described change |
| `/batch` | Split a large change into parallel subagents in worktrees |
| `/doctor` | Diagnose installation, settings, and `CLAUDE.md` problems |
| `/debug` | Turn on debug logging and troubleshoot the session |

`/commit`, `/rebase`, and `/review-pr` are not standard entries in the current command reference; `/review` is now an alias of `/code-review`. They may be supplied by your own skills or plugins. Use `/code-review` for the documented review workflow. `/schedule` runs cloud scheduled tasks; `/loop` depends on the local session remaining open.

## Context files

Persistent instructions can come from `CLAUDE.md`, `.claude/CLAUDE.md`, user-level `~/.claude/CLAUDE.md`, and `.claude/rules/`. Auto memory keeps learned preferences and notes separately; the first 200 lines or 25 KB of its `MEMORY.md` index load at startup, with detailed files read on demand.

Claude Code v2.1.277 and later can also load `AGENTS.md`. By default this happens when no `CLAUDE.md` or `CLAUDE.local.md` exists in the working directory or its parents. The **Project instructions** setting in `/config` can switch to reading both, only `CLAUDE.md`, or only managed instructions. Check `/context` to see what loaded.

The following is an optional organization pattern for additional context files. Names such as `persona.md` and `lessons.md` have no special loading behavior: import them with `@persona.md` in `CLAUDE.md`, or ask Claude to read them when needed.

| File            | Purpose                                                                                 |
| --------------- | --------------------------------------------------------------------------------------- |
| `CLAUDE.md`     | Project rules and working conventions; instructions guide behavior but are not enforced permissions. |
| `persona.md`    | Tone and voice — how you speak, how sentences end, which first person, energy level.    |
| `lessons.md`    | Error log — one line per mistake, so the same error isn't repeated twice.               |
| `references.md` | Good examples and patterns to point at ("do it like this") — shortens instructions, raises accuracy. |
| `ng-rules.md`   | Forbidden expressions, structures, or styles you never want to see again.               |
| `glossary.md`   | Internal slang, abbreviations, and terms of your world — kills the "I don't know what you mean" replies. |

Keep startup instructions concise; move detailed examples and references to files loaded when needed.

## Settings

Settings have several scopes:

| File | Scope |
| --- | --- |
| `~/.claude/settings.json` | Personal defaults across projects |
| `.claude/settings.json` | Shared project configuration |
| `.claude/settings.local.json` | Personal project overrides |

Local settings override shared project settings, which override user settings; managed policies and command-line settings can take precedence. Keep a manually created local settings file out of Git.

My configuration: [claude/settings.json in dotfiles](https://github.com/OzzyCzech/dotfiles/blob/main/claude/settings.json).

## Status line

The built-in [`/statusline` command](https://code.claude.com/docs/en/commands) can configure a custom line below the prompt. See [Claude Code Status Line](../status-line) for selected projects, including my own status line and the polished [ctxline](https://ctxline.js.org/).

## Account switching

[claude-swap](https://github.com/realiti4/claude-swap) is an MIT-licensed account manager for the Claude Code CLI and VS Code extension on macOS, Linux, and Windows. It provides a usage dashboard, manual switching, automatic rotation near usage limits, and parallel sessions under different accounts.

```bash
uv tool install claude-swap
cswap add       # save the account currently logged into Claude Code
cswap list      # show accounts, usage, and reset times
cswap switch 2  # change the default account
cswap run 2     # use account 2 in this terminal only
cswap auto      # monitor usage and rotate accounts automatically
```

To add another account, log into Claude Code with it and run `cswap add` again. The project advises against running `/logout` first, because it may revoke the previous account's saved refresh token. Session mode shares settings and chat history by default; `cswap run 2 --no-share-history` keeps that account's history separate. Checked on 2026-11-21.

## Claude Code Status

- [Claude service status](https://status.claude.com/) — official incident and availability dashboard
- [Downdetector](https://downdetector.com/status/claude-ai/) — user reports for Claude

## 🔗 Related

- [Plugins](../plugins) — plugin marketplace overview
- [Skill Collections](../../../skills/skill-collections) — open-source skill collections

## Sources

Official documentation checked on 2026-12-19:

- [Commands](https://code.claude.com/docs/en/commands) — built-in commands and bundled skills.
- [Skills](https://code.claude.com/docs/en/skills) — skill structure, locations, and invocation.
- [Memory](https://code.claude.com/docs/en/memory) — instruction loading, `AGENTS.md`, imports, rules, and auto memory limits.
- [Settings](https://code.claude.com/docs/en/settings) — scopes and precedence.
