---
type: CommandRun
title: List Hermes memories and startup directories
description: Terminal command completed successfully
resource: agentmemory://observation/obs_mxxxyclv_12672fb47600
tags: ["shell directory listing", "Hermes memory files", "commandrun"]
timestamp: 2026-12-22T00:04:00.979630+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 2
confidence: 1
---
# Summary

The command inspected two directories and returned their top-level entries without errors. It confirmed the expected Hermes memory files and a broader startup directory containing configuration, documentation, hooks, logs, and utility files.

## Facts
- Command: ls ~/.hermes/memories and ls ~/.startup, exit code 0
- ~/.hermes/memories contains MEMORY.md, MEMORY.md.lock, USER.md, and USER.md.lock
- ~/.startup contains LICENSE-MIT.txt, Notebook.md, README.md, SECURITY.md, Workspaces, agents.config.json, basic-memory, docs, environment.yml, hooks, logs, mx-button6-remap.sh, pve_notes_guide.md, pyrightconfig.json, rescan_drives.sh, test-untracked-1.tmp, vscode_extensions.txt, and zsh
- No error message was returned

## Concepts
- shell directory listing
- Hermes memory files

_Importance: 2 · Confidence: 1_
