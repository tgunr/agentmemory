---
type: CommandRun
title: List Hermes Ollama scripts directory
description: Attempting to inspect scripts in ~/.hermes/profiles/ollama/scripts/
resource: agentmemory://observation/obs_mvmguquw_5e890c783098
tags: ["bash shell configuration error", "environment initialization failure", "login shell profile error", "commandrun"]
timestamp: 2026-10-24T14:00:26.739970+00:00
source: agentmemory
session_id: local-7762db6b731d3fa65e453ad2982e8cfc1a9ccefb688b2780d35974c5f87ca38b
importance: 3
confidence: 1
---
# Summary

The attempt to list files in the Hermes Ollama scripts directory failed due to a shell configuration error. The bash login shell is attempting to change directory into a non-existent path (/Users/davec/.joe) during initialization.

## Facts
- Command: bash -lc 'ls -la /Users/davec/.hermes/profiles/ollama/scripts/'
- Error encountered: /opt/homebrew/bin/bash: line 4: cd: /Users/davec/.joe: No such file or directory
- Exit code: 126

## Concepts
- bash shell configuration error
- environment initialization failure
- login shell profile error

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/`

_Importance: 3 · Confidence: 1_
