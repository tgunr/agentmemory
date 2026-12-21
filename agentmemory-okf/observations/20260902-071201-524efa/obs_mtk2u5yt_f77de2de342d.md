---
type: discovery
title: Viewed hermes-workspace-context skill definition
description: skill_view tool invoked for skill "hermes-workspace-context"
resource: agentmemory://observation/obs_mtk2u5yt_f77de2de342d
tags: ["Hermes workspace configuration", "hermes desktop --cwd", "terminal.cwd", "git worktrees", "profiles vs workspaces", "discovery"]
timestamp: 2026-09-02T12:33:08.016032+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the hermes-workspace-context skill content, which documents how Hermes determines the working directory/project root across CLI, Desktop, gateways, cron, profiles, and git worktrees. Key rules include that Desktop --cwd only applies at launch, sessions retain old state until restarted, profiles don't sandbox filesystem access, and worktrees are better for parallel agent isolation on the same repo.

## Facts
- Skill name: hermes-workspace-context, version 1.0.0, author Hermes Agent, license MIT, platforms linux/macos/windows
- Workspace/project root source depends on interface: CLI/TUI launch directory, Desktop --cwd or HERMES_DESKTOP_CWD, gateway/cron terminal.cwd in ~/.hermes/config.yaml, profiles, git worktrees
- hermes desktop --cwd <path> is launch-time only and does not change CWD of an already-running Desktop session
- Profiles isolate config, memory, sessions, skills, cron jobs, and gateway state but do not restrict filesystem access
- Git worktrees are recommended over cwd-only isolation for parallel agents editing the same repository
- Use absolute paths for durable terminal.cwd config; HERMES_HOME on ZFS enables reliable remote sessions

## Concepts
- Hermes workspace configuration
- hermes desktop --cwd
- terminal.cwd
- git worktrees
- profiles vs workspaces

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
