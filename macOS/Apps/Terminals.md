---
title: Terminals
description: Terminal emulators for macOS — general-purpose GPU-accelerated apps and newer workspaces built around projects and AI agents.
created: 2026-04-01
updated: 2026-12-18
---

Terminal emulators for macOS, split into two groups: general-purpose emulators, and the newer wave of workspaces that organize shells by project and are built for running several CLI agents side by side. Most of the general-purpose ones install via `brew install --cask <name>`.

## General-purpose emulators

- **[Rex](https://superlogical.com/rex)** — terminal and multiplexer from Superlogical, the team behind Ghostty, built on libghostty. Sessions run on a local or remote Rex Server (SSH, Tailscale) and keep running after the app closes; after a reboot, programs restart via commands they register with Rex. Agents such as Claude Code and Codex show working, waiting or done status on tabs, and the `rex` CLI with Lua scripting lets them open tabs, split panes, send input and read output on any connected host. Free with no account; macOS 15+, iPhone/iPad app, servers for Linux and FreeBSD, Windows in alpha.
- **[Ghostty](https://ghostty.org/)** — GPU-accelerated terminal in Zig with platform-native UI, ligatures and image protocol support; macOS 13+ and Linux, open source (MIT). Its core `libghostty` powers Rex, cmux, Kero, rootshell, Wortel and Graftty.
- **[iTerm2](https://iterm2.com/)** — long-standing Terminal replacement with split panes, search, autocomplete, paste history and deep customization. Version 3.7 (September 2026) added tab groups, an iOS companion app and a [Claude Code integration](https://iterm2.com/claude-code-integration.html), alongside built-in [AI chat](https://iterm2.com/documentation-ai-chat.html) with OpenAI-compatible providers; macOS 13+, open source.
- **[Kaku](https://kaku.fun/)** — Metal-accelerated macOS terminal with preconfigured fonts and themes, WezTerm-style Lua config and optional AI chat; open source (MIT).
- **[Kitty](https://sw.kovidgoyal.net/kitty/)** — GPU-accelerated, highly configurable terminal with image support and a tiling window system; open source (GPL-3.0).
- **[Alacritty](https://alacritty.org/)** — minimal OpenGL-accelerated terminal in Rust focused on speed, leaving tabs and splits to a multiplexer; open source (Apache-2.0).
- **[WezTerm](https://wezterm.org/)** — GPU-accelerated terminal and multiplexer in Rust with Lua config; no stable release since February 2024, only nightly builds.
- **[Hyper](https://hyper.is/)** — terminal built on web technologies with plugins and themes; last release (3.4.1) dates to January 2023.
- **[rootshell](https://rootshell.com/)** — libghostty-based terminal for iPhone, iPad, Vision Pro and Mac with built-in SSH, Mosh-compatible roaming and AI chat; free, open source (MIT).

## Agent and project workspaces

- **[Graftty](https://github.com/btucker/graftty)** — libghostty multiplexer that organizes persistent sessions by Git worktree, with optional Codex and Claude integration; open source (MIT).
- **[Vertical Tabs](https://verticaltabs.com/)** — terminal workspace for coding agents with project workspaces, agent status indicators and a built-in Git GUI.
- **[Wortel](https://wortel.sh/)** — native Swift terminal on libghostty with persistent sessions, a Git worktree per branch and notifications when agents go idle; free, macOS 14+.
- **[Okena](https://www.okena.dev/)** — Rust multiplexer on GPUI (Zed's framework) that shows projects as side-by-side columns for running several CLI agents; open source (MIT).
- **[cmux](https://cmux.com/)** — libghostty-based terminal for managing multiple coding agents, with vertical tabs, attention notifications, an embedded browser and a CLI API; open source (GPL).
- **[Kero](https://kero.sh/)** — project-centric workspace with persistent tabs and panes, a git panel, file browser and browser panes for local servers; open source (GPL-3.0).
- **[ShellBoard](https://calmbit.cz/en/shellboard)** — Tauri-based workspace from Prague's Calmbit that groups shells by project and restores full sessions; free for macOS, Linux and Windows.
- **[Warp](https://www.warp.dev/)** — open-source Rust terminal turned agentic development environment, with an Agent CLI and Factories for orchestrating fleets of agents.

Terminals aimed primarily at orchestrating agents rather than at being a shell live in [Coding Agent Tools](/ai/tools/coding-agent-tools/).
