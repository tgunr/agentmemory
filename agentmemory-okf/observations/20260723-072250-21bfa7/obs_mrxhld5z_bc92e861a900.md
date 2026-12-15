---
type: CommandRun
title: Inspect remote .zshrc configuration
description: SSH into pve.root to examine shell environment setup
resource: agentmemory://observation/obs_mrxhld5z_bc92e861a900
tags: ["zsh configuration", "environment variables", "shell initialization", "Qdrant", "PATH management", "commandrun"]
timestamp: 2026-07-23T12:27:47.298569+00:00
source: agentmemory
session_id: 20260723_072250_21bfa7
importance: 3
confidence: 1
---
# Summary

The user executed a remote command via SSH to inspect specific lines of the .zshrc file on the 'pve' host. This was done to understand the environment variables, PATH configuration, and custom shell initialization logic used on the server.

## Facts
- Remote shell uses a custom startup script at $HOME/.startup/zsh/init.zsh
- QDRANT_URL is set to https://pve.local:6333
- QDRANT_COLLECTION_NAME is set to memories
- PATH includes local bin directories, pyenv, pipx, and opencode
- Shell tracks nesting via PREV_SHLVL and __startup_completed

## Concepts
- zsh configuration
- environment variables
- shell initialization
- Qdrant
- PATH management

## Files
- `/root/.zshrc`

_Importance: 3 · Confidence: 1_
