---
type: CommandRun
title: Failed restore-hermes-desktop command not found
description: Terminal attempt to restore projects-all state reported no executable
resource: agentmemory://observation/obs_mxm3zxmj_1c1ec4849ccb
tags: ["shell command not found", "PATH resolution", "pipeline exit status masking", "terminal tool", "commandrun"]
timestamp: 2026-12-13T17:19:58.459510+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 3
confidence: 1
---
# Summary

An attempt was made to run restore-hermes-desktop with --expect projects-all, but the executable was not found by /opt/homebrew/bin/bash. Because output was piped through tail, the tool showed exit_code 0 despite the underlying command failure, so success should not be inferred.

## Facts
- Ran terminal command restore-hermes-desktop --expect projects-all
- Shell output was: /opt/homebrew/bin/bash: line 5: restore-hermes-desktop: command not found
- Tool status was ok and exit_code was 0, likely because the pipeline's final tail command succeeded
- The command appears unavailable or not on PATH in the current environment

## Concepts
- shell command not found
- PATH resolution
- pipeline exit status masking
- terminal tool

_Importance: 3 · Confidence: 1_
