---
type: CommandRun
title: Cleanup macOS LaunchAgents
description: Removing deprecated and disabled plist backup files
resource: agentmemory://observation/obs_mxokrvry_ea2fd728bb5e
tags: ["macOS LaunchAgents", "plist cleanup", "symlink management", "commandrun"]
timestamp: 2026-12-15T10:45:08.638131+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 3
confidence: 1
---
# Summary

The agent performed a cleanup of the user's LaunchAgents directory by removing old, disabled, or backup plist files related to ollama, turboquant, and selenium. It then verified the state of the directory and checked the status of the modeswitcher symlink.

## Facts
- Deleted several backup and disabled plist files in ~/Library/LaunchAgents
- Deleted: com.davec.ollama-lan.plist.bak-20261109-222834, com.davec.ollama-lan.plist.disabled, com.turboquant.serve.plist.disabled-20260827, com.turboquant.serve.plist.disabled-20261001, com.davec.llamacpp.plist.disabled, and homebrew.mxcl.selenium-server.plist.disabled
- Verified remaining files: com.davec.agentmemory-logrotate.plist, com.davec.ollama-lan.plist, com.github.agentmemory.plist, and net.polymicro.ollama.plist
- com.davec.modeswitcher.plist is a symlink pointing to /Volumes/alpha/sources/mode-switcher/com.davec.modeswitcher.plist

## Concepts
- macOS LaunchAgents
- plist cleanup
- symlink management

## Files
- `~/Library/LaunchAgents/com.davec.ollama-lan.plist`
- `~/Library/LaunchAgents/com.github.agentmemory.plist`
- `~/Library/LaunchAgents/com.davec.modeswitcher.plist`

_Importance: 3 · Confidence: 1_
