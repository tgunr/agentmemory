---
type: file_edit
title: Remove Ollama auto-start logic from zsh init
description: Editing /Users/davec/.startup/zsh/darwin/init.zsh
resource: agentmemory://observation/obs_mtg6flyg_0cd0c3c40b18
tags: ["zsh startup script", "shell initialization", "conditional service execution", "zshrc", "file_edit"]
timestamp: 2026-08-30T19:02:42.661425+00:00
source: agentmemory
session_id: 20260830_134705_605a0b
importance: 4
confidence: 0.9
---
# Summary

The shell initialization script was modified to stop automatically attempting to start the Ollama service based on the hostname. This removes the dependency on the start-ollama.sh script during shell startup on 'mini' machines.

## Facts
- Removed conditional block that checks if hostname starts with 'mini'
- Removed command to start ollama via $HOME/.ollama/start-ollama.sh if not running

## Concepts
- zsh startup script
- shell initialization
- conditional service execution
- zshrc

## Files
- `/Users/davec/.startup/zsh/darwin/init.zsh`

_Importance: 4 · Confidence: 0.9_
