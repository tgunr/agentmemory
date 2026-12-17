---
type: discovery
title: Explore Kilo configuration and application directories
description: Listing contents of .kilocode, .kilo worktrees, and Kilo Desktop support files
resource: agentmemory://observation/obs_mvvljrrq_8832cf59e916
tags: ["directory structure", "configuration management", "application support files", "worktrees", "discovery"]
timestamp: 2026-10-30T23:21:48.371937+00:00
source: agentmemory
session_id: local-809603915d76a94867ca84ba378e25690ce720b560a15602b342808506964dc2
importance: 3
confidence: 1
---
# Summary

The agent explored the filesystem to locate Kilo-related configuration, rules, and application data. This provides context on where the agent's skills, rules, and desktop-specific settings are stored.

## Facts
- The ~/.kilocode directory contains core configuration including skills, rules, mcp.json, and workflows.
- There is an active worktree located at ~/.kilo/worktrees/sumptuous-rhodium.
- Kilo Desktop application data is stored in ~/Library/Application Support/Kilo Desktop, including preferences.json and various database/session files.

## Concepts
- directory structure
- configuration management
- application support files
- worktrees

## Files
- `~/.kilocode/mcp.json`
- `~/.kilocode/rules`
- `~/.kilocode/skills`
- `~/.kilo/worktrees/sumptuous-rhodium`
- `~/Library/Application Support/Kilo Desktop/preferences.json`

_Importance: 3 · Confidence: 1_
