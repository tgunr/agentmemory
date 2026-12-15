---
type: FileRead
title: Read macOS ZSH initialization script
description: /Users/davec/.startup/zsh/darwin/init.zsh
resource: agentmemory://observation/obs_mtg60peu_ff329c8a6a7b
tags: ["zsh configuration", "shell environment variables", "version managers (pyenv, rbenv, nodenv, nvm)", "path management", "fileread"]
timestamp: 2026-08-30T18:51:07.298023+00:00
source: agentmemory
session_id: 20260830_134705_605a0b
importance: 3
confidence: 1
---
# Summary

The user read the primary ZSH configuration file for macOS to understand the existing shell environment, tool paths, and version managers in use.

## Facts
- Sets environment variables for LANG, LC_ALL, EDITOR (emacsclient), and VISUAL.
- Configures paths for Google Cloud SDK, Go (GOPATH), Rust (cargo), Node.js, Docker, Bun, and Windsurf.
- Initializes version managers: pyenv, rbenv, nodenv, and nvm.
- Includes conditional logic to start ollama if the hostname starts with 'mini'.
- Sources Homebrew, macOS aliases, and macOS environment variables from other local files.
- Sets MCP_SETTINGS_PATH for Auto-Warpify.

## Concepts
- zsh configuration
- shell environment variables
- version managers (pyenv, rbenv, nodenv, nvm)
- path management

## Files
- `/Users/davec/.startup/zsh/darwin/init.zsh`

_Importance: 3 · Confidence: 1_
