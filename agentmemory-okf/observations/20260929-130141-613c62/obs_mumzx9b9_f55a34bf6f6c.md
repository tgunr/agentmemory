---
type: CommandRun
title: Search for openwarp projects across home directories and volumes
description: Recursive find for openwarp* in common macOS directories and /Volumes
resource: agentmemory://observation/obs_mumzx9b9_f55a34bf6f6c
tags: ["filesystem search", "find command", "workspace discovery", "macOS directories", "security scan", "commandrun"]
timestamp: 2026-09-29T18:14:34.339369+00:00
source: agentmemory
session_id: 20260929_130141_613c62
importance: 4
confidence: 1
---
# Summary

A filesystem search for openwarp* ran across common home directories and mounted volumes and found several macOS workspace locations. It timed out after 300 seconds before completing, so matches may be partial. The command was security-flagged for an unresolved nested executable body but was auto-approved by smart approval.

## Facts
- Searched ~/Desktop, ~/Documents, ~/Downloads, ~/Projects, ~/src, ~/source, ~/code, ~/Developer, and ~/sources, plus each directory under /Volumes/, using find with maxdepth 3 for openwarp* and excluding paths containing target, .git, or node_modules.
- Found /Users/davec/Desktop/openwarp and its workspace files /Users/davec/Desktop/openwarp/openwarp.code-workspace and /Users/davec/Desktop/openwarp/.vscode/openwarp.code-workspace.
- Found /Volumes/ai/src/openwarp and /Volumes/ai/src/openwarp.1, including /Volumes/ai/src/openwarp.1/openwarp.code-workspace.
- Command timed out after 300s with exit code 124; security scan flagged an unresolved nested executable body and smart approval auto-approved it.
- Search results may be incomplete because the command did not finish.

## Concepts
- filesystem search
- find command
- workspace discovery
- macOS directories
- security scan

## Files
- `/Users/davec/Desktop/openwarp`
- `/Users/davec/Desktop/openwarp/openwarp.code-workspace`
- `/Users/davec/Desktop/openwarp/.vscode/openwarp.code-workspace`
- `/Volumes/ai/src/openwarp`
- `/Volumes/ai/src/openwarp.1`
- `/Volumes/ai/src/openwarp.1/openwarp.code-workspace`

_Importance: 4 · Confidence: 1_
