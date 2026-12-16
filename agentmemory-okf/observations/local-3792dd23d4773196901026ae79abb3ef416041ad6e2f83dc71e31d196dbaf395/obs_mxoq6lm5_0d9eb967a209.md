---
type: CommandRun
title: Search AGENTS.md for build and setup instructions
description: Grep build-related keywords in project documentation
resource: agentmemory://observation/obs_mxoq6lm5_0d9eb967a209
tags: ["Rust build system", "Agent skill management", "WarpUI", "TUI (Text User Interface)", "bootstrap script", "commandrun"]
timestamp: 2026-12-15T13:16:33.389447+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 4
confidence: 1
---
# Summary

The user searched the AGENTS.md file for keywords related to building, toolchains, and dependencies. This revealed the primary entry points for development (bootstrap, run, run-tui) and the mechanism for managing common agent skills.

## Facts
- Project setup is primarily handled via `./script/bootstrap`.
- `./script/bootstrap` manages platform-specific setup and agent skill installation from `skills-lock.json`.
- `./script/run` builds/runs the GUI desktop app; `./script/run-tui` builds/runs the `crates/warp_tui` TUI.
- `skills-lock.json` is the standard lock file managed by `npx skills`.
- To avoid interactive prompts in non-interactive flows, use `WARP_COMMON_SKILLS_INSTALL_TARGET=project` or specific flags.
- The project is a Rust-based terminal emulator using a custom **WarpUI** framework.

## Concepts
- Rust build system
- Agent skill management
- WarpUI
- TUI (Text User Interface)
- bootstrap script

## Files
- `AGENTS.md`

_Importance: 4 · Confidence: 1_
