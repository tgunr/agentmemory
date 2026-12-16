---
type: discovery
title: Kanban Task Discovery: reveal-in-Finder utility
description: Details for task t_a8e6443f
resource: agentmemory://observation/obs_mxoo1gov_762d1df4901d
tags: ["macOS Finder integration", "path resolution", "Electron shell.showItemInFolder", "platform-specific guards", "discovery"]
timestamp: 2026-12-15T12:16:34.495664+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 5
confidence: 1
---
# Summary

The agent retrieved information about an active Kanban task focused on implementing a macOS-specific utility for revealing files in Finder. This task involves path resolution logic and platform-specific shell commands.

## Facts
- Task ID: t_a8e6443f
- Goal: Implement a reusable function to reveal designs-folder items in macOS Finder.
- Technical approach: Resolve absolute path from a single source of truth designs root and use macOS-specific mechanisms like `open -R` or Electron's `shell.showItemInFolder`.
- Requirements: Handle missing files by opening the parent folder, refuse paths outside the designs root, and ensure the function is UI-agnostic.
- Workspace path: /Users/davec/.hermes/kanban/workspaces/t_a8e6443f

## Concepts
- macOS Finder integration
- path resolution
- Electron shell.showItemInFolder
- platform-specific guards

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_a8e6443f`

_Importance: 5 · Confidence: 1_
