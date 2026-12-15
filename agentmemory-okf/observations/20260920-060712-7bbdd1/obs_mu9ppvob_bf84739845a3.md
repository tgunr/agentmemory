---
type: FileRead
title: Read Hermes Workspace Context Skill Documentation
description: Exploring SKILL.md for workspace management rules
resource: agentmemory://observation/obs_mu9ppvob_bf84739845a3
tags: ["working directory", "git worktrees", "Hermes profiles", "CWD management", "workspace isolation", "fileread"]
timestamp: 2026-09-20T11:07:53.551209+00:00
source: agentmemory
session_id: 20260920_060712_7bbdd1
importance: 5
confidence: 1
---
# Summary

The agent read the documentation for the 'hermes-workspace-context' skill. This file outlines how Hermes determines its working directory across different interfaces (CLI, Desktop, Gateways) and provides instructions for switching projects or isolating agents using worktrees and profiles.

## Facts
- Hermes uses the working directory (CWD) as the project root for all filesystem tools and commands.
- Desktop app CWD is set via `hermes desktop --cwd <path>` or `HERMES_DESKTOP_CWD` at launch only.
- Existing Desktop sessions do not update CWD; they must be restarted.
- CLI/TUI uses the directory from which the command is executed.
- Persistent CWD is configured via `terminal.cwd` in `~/.hermes/config.yaml`.
- Git worktrees are recommended for parallel agent isolation.
- Profiles provide isolated state/config but do not sandbox filesystem access.

## Concepts
- working directory
- git worktrees
- Hermes profiles
- CWD management
- workspace isolation

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md`

_Importance: 5 · Confidence: 1_
