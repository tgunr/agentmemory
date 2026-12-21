---
type: discovery
title: hermes-workspace-context skill details
description: skill_view output for workspace management skill
resource: agentmemory://observation/obs_muwg7939_996a5cc378dd
tags: ["Hermes workspace configuration", "project root resolution", "Hermes profiles", "git worktrees", "HERMES_HOME", "discovery"]
timestamp: 2026-10-06T09:00:10.050063+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 4
confidence: 1
---
# Summary

Viewed the hermes-workspace-context skill, which documents how Hermes determines project roots and working directories across CLI/TUI, Desktop app, gateways, cron, profiles, and git worktrees. It includes key rules such as launch-time-only Desktop cwd behavior, the need to restart sessions after config changes, absolute paths for durable config, and worktree-based isolation for parallel agents.

## Facts
- Skill name: hermes-workspace-context, version 1.0.0, author: Hermes Agent, license: MIT, platforms: linux/macos/windows
- Tags: hermes, desktop, cwd, workspace, profiles, worktrees, configuration
- Related skills: hermes-agent, debugging-hermes-tui-commands
- Desktop app cwd is launch-time only: hermes desktop --cwd <path> or HERMES_DESKTOP_CWD env var; does not retarget an already-running session
- CLI/TUI uses the launch directory as project root; gateway/cron uses terminal.cwd in ~/.hermes/config.yaml or active profile
- Profiles isolate config/memory/sessions but are not filesystem sandboxes
- Git worktrees recommended for parallel agent isolation on the same repo
- HERMES_HOME on remote ZFS enables reliable remote sessions with SQLite performance and snapshots

## Concepts
- Hermes workspace configuration
- project root resolution
- Hermes profiles
- git worktrees
- HERMES_HOME

_Importance: 4 · Confidence: 1_
