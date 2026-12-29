# Awesome Multi-Agent IDEs [![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> IDEs and workspaces for running several coding agents at once.

A multi-agent IDE runs more than one coding agent in parallel and keeps their files apart, usually with a Git worktree, container, or remote machine per task. Single-agent chat tools, model APIs, and agent frameworks are out of scope.

## Contents

- [Desktop workspaces](#desktop-workspaces)
- [Terminal orchestrators](#terminal-orchestrators)
- [Web and team workspaces](#web-and-team-workspaces)
- [Editors with parallel agents](#editors-with-parallel-agents)

## Desktop workspaces

- [Agentastic](https://www.agentastic.dev) - Native macOS IDE that runs each coding agent in its own Git worktree or container, with an editor, terminal, browser, and review.
- [Conductor](https://www.conductor.build) - macOS app for running Claude Code, Codex, Cursor, and OpenCode in isolated workspaces.
- [Emdash](https://emdash.com) - Open source desktop app for parallel coding agents, each in a Git worktree, on the local machine or over SSH.
- [Jackalope](https://jackalope.dev) - Open source desktop workspace for Codex, Claude Code, Gemini CLI, and other agents in parallel Git worktrees on Windows, macOS, and Linux.
- [Nimbalyst](https://nimbalyst.com) - Visual workspace for running Claude Code, Codex, and OpenCode in parallel, with markdown, mockup, and diagram review.
- [Orca](https://orca.dev) - Open source workspace for a fleet of coding agents on your own subscriptions, with desktop, mobile, and remote runtimes.
- [Orchestrator](https://orchestrator.inc) - Desktop and phone apps that plan, run, and review fleets of coding agents through to a merged pull request.
- [Paradev](https://paradev.com) - Open source desktop app for orchestrating coding agents in parallel on your own subscriptions.
- [Paseo](https://paseo.sh) - Local daemon, with desktop, mobile, and web clients, for supervising multiple coding agents.
- [T3 Code](https://t3.codes) - Desktop and phone control plane for Claude Code, Codex, and other coding agents.
- [Tesseract](https://tesseract.dev) - Desktop app for Windows, macOS, and Linux that runs Claude Code, Codex, Gemini CLI, OpenCode, and other coding agents, a different one per conversation, each able to work in its own Git worktree.
- [Xum](https://github.com/coder/xum) - Desktop multiplexer for parallel coding agents, with Git worktrees and SSH. Renamed from Mux.

## Terminal orchestrators

- [Claude Squad](https://github.com/smtg-ai/claude-squad) - Terminal app that runs Claude Code, Codex, OpenCode, and Amp in separate tmux sessions and Git worktrees.
- [CLI Agent Orchestrator](https://github.com/awslabs/cli-agent-orchestrator) - AWS Labs supervisor that coordinates coding CLIs inside isolated tmux sessions.
- [cmux](https://cmux.com) - Native macOS terminal, built on Ghostty, for parallel agent workspaces, with notification rings and a scriptable socket.
- [dmux](https://dmux.ai) - Dev agent multiplexer that pairs coding agents with Git worktrees over tmux.
- [Gas Town](https://github.com/gastownhall/gastown) - Workspace manager that coordinates many coding agents and keeps their work in Git.
- [herdr](https://herdr.dev) - Runtime and terminal multiplexer that coding agents live on, with persistent workspaces.
- [Muxflow](https://gal064.github.io/muxflow/) - Remote-first tmux IDE for parallel coding agents on local and SSH hosts, with desktop and mobile notifications.

## Web and team workspaces

- [Multica](https://multica.ai) - Team board where people and coding agents share issues, pull requests, and review.
- [Polaris](https://plrs.sh) - A multiplayer workspace for coding agents in the cloud.
- [Vibe Kanban](https://www.vibekanban.com) - Kanban board for queuing tasks across Claude Code, Codex, and other coding agents.

## Editors with parallel agents

- [Cursor](https://cursor.com) - AI-native editor that runs parallel local and cloud agents, including Git worktree isolation.
- [Google Antigravity](https://antigravity.google) - Agent-first development platform that runs parallel coding agents in isolated Git worktrees, with a desktop app and an IDE.
- [Warp](https://www.warp.dev) - Terminal and agent platform that runs several coding agents at once, including a parent agent that spawns and coordinates others.
- [Zed](https://zed.dev) - Editor with parallel agent threads and the Agent Client Protocol.

## Related Lists

- [Awesome ADE](https://github.com/kyrolabs/awesome-ade#readme) - Open source agentic development environments, from orchestrators to sandboxes and harnesses.
- [Awesome Agent Clients](https://github.com/arach/awesome-agent-clients#readme) - Apps, TUIs, dashboards, and remotes that run and steer coding agents.
- [Awesome Agent Orchestrators](https://github.com/andyrewlee/awesome-agent-orchestrators#readme) - Tools for orchestrating coding agents.
- [Awesome AI Agent Orchestrators](https://github.com/jellydn/awesome-ai-agent-orchestrators#readme) - Coding-agent orchestrators and the tools around them.
- [Awesome Software Factories](https://github.com/varun1505/awesome-software-factories#readme) - Systems that run coding agents autonomously, in parallel, and in loops.

## Contributing

Contributions are welcome. Read [contributing.md](contributing.md) before opening a pull request.

## Footnotes

Entries were checked against each project's public site or repository in December 2026. Conductor joined Meta in November 2026. The team first said the product would wind down, then said the Mac app would keep shipping. Jackalope is built by the maintainer of this list.
