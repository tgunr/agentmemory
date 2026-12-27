---
type: FileRead
title: Read project_tree.py module docstring
description: Lines 537-570 requested; content showed lines 1-40 due to truncation
resource: agentmemory://observation/obs_msacnbge_d6a5a92abb8a
tags: ["project tree builder", "dependency injection", "git worktree common-dir probe", "fileread"]
timestamp: 2026-08-01T12:30:20.600785+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 5
confidence: 1
---
# Summary

Read the beginning of project_tree.py, which defines the single source of truth for grouping sessions into projects, repos, and lanes in the TUI gateway. The module is designed to be pure and unit-testable, with injected resolvers for git identity and directory existence. It maintains backward compatibility with the renderer's persisted state ids while fixing worktree double-counting.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/project_tree.py
- Total lines: 768; file size: 30472 bytes; read was truncated
- The module is an authoritative project -> repo -> lane -> session tree builder for the desktop sidebar
- It is pure with git resolution injected via a ``resolve`` callable for unit testing
- It mirrors the desktop's former client-side grouping (workspace-groups.ts) for byte-compatible ids
- Linked worktrees are folded under their MAIN repo via a git common-dir probe

## Concepts
- project tree builder
- dependency injection
- git worktree common-dir probe

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/project_tree.py`

_Importance: 5 · Confidence: 1_
