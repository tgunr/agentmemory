---
type: CommandRun
title: List ~/.startup directory contents
description: Terminal command listing startup dir and searching zshrc/zprofile for startup references
resource: agentmemory://observation/obs_mxxj9t22_7df7317f7ae7
tags: ["shell startup directory", "dotfiles", "zsh configuration", "commandrun"]
timestamp: 2026-12-21T17:13:01.274031+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

A terminal command listed the contents of the ~/.startup directory, revealing 18 entries including config files, scripts, docs, and subdirectories. A subsequent grep of ~/.zshrc and ~/.zprofile for "startup" found no references, indicating the directory is not currently sourced by shell config files. This suggests ~/.startup may be a manually managed startup configuration collection awaiting integration.

## Facts
- ~/.startup contains: agents.config.json, basic-memory, docs, environment.yml, hooks, LICENSE-MIT.txt, logs, mx-button6-remap.sh, Notebook.md, pve_notes_guide.md, pyrightconfig.json, README.md, rescan_drives.sh, SECURITY.md, test-untracked-1.tmp, vscode_extensions.txt, Workspaces, zsh
- grep for "startup" in ~/.zshrc and ~/.zprofile returned no matches
- Command exit code was 0 with no error

## Concepts
- shell startup directory
- dotfiles
- zsh configuration

## Files
- `~/.startup`
- `~/.zshrc`
- `~/.zprofile`

_Importance: 3 · Confidence: 1_
