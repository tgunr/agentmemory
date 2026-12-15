---
type: CommandRun
title: List Hermes profiles directory
description: Attempted to list scripts in ~/.hermes/profiles/ollama/scripts/
resource: agentmemory://observation/obs_mvmgv32e_c6d46c0c75f7
tags: ["shell environment error", "directory not found", "Hermes profiles", "commandrun"]
timestamp: 2026-10-24T14:00:42.561519+00:00
source: agentmemory
session_id: local-7762db6b731d3fa65e453ad2982e8cfc1a9ccefb688b2780d35974c5f87ca38b
importance: 2
confidence: 1
---
# Summary

The attempt to list files in the Hermes profiles directory failed. The error suggests a configuration or shell initialization issue involving a non-existent directory (/Users/davec/.joe) rather than a simple permission issue on the target directory.

## Facts
- Command executed: ls -la ~/.hermes/profiles/ollama/scripts/
- Command failed with exit code 126
- Error message indicates a failed directory change to /Users/davec/.joe: No such file or directory

## Concepts
- shell environment error
- directory not found
- Hermes profiles

## Files
- `~/.hermes/profiles/ollama/scripts/`

_Importance: 2 · Confidence: 1_
