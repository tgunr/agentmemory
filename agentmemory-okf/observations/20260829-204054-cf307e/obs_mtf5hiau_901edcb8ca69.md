---
type: discovery
title: Viewed hermes-workspace-context skill documentation
description: skill_view tool returned skill metadata and usage documentation
resource: agentmemory://observation/obs_mtf5hiau_901edcb8ca69
tags: ["Hermes workspace configuration", "working directory management", "Desktop cwd launch behavior", "Hermes profiles", "git worktrees", "discovery"]
timestamp: 2026-08-30T01:48:25.440138+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 4
confidence: 1
---
# Summary

The skill_view tool retrieved the hermes-workspace-context skill documentation explaining how Hermes determines the project root across CLI/TUI, Desktop, gateways/cron, profiles, and git worktrees. It documents key rules such as --cwd being launch-time only, profiles not being filesystem sandboxes, and worktrees being safer for parallel agent isolation. This configuration knowledge governs where Hermes edits files and runs terminal commands.

## Facts
- Skill name: hermes-workspace-context
- Description: Manage Hermes project roots, working directories, Desktop cwd launch behavior, profiles, and worktrees
- Tags: hermes, desktop, cwd, workspace, profiles, worktrees, configuration
- Related skills: hermes-agent, debugging-hermes-tui-commands
- Working directory is the project root; source varies by interface (CLI/TUI launch dir, Desktop --cwd, gateway/cron terminal.cwd in ~/.hermes/config.yaml, profiles, git worktrees)
- hermes desktop --cwd is launch-time only and does not retarget an already-running Desktop app/session
- Profiles isolate config/state but do not restrict filesystem access
- Git worktrees are recommended over cwd-only isolation for parallel agents editing the same repository
- Use absolute paths for durable terminal.cwd config

## Concepts
- Hermes workspace configuration
- working directory management
- Desktop cwd launch behavior
- Hermes profiles
- git worktrees

_Importance: 4 · Confidence: 1_
