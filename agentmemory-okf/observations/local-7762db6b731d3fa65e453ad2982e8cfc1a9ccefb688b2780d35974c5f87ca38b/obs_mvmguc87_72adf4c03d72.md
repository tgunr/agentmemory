---
type: CommandRun
title: Ollama scripts listing failed due to missing cd target
description: Terminal command attempted to list ~/.hermes/profiles/ollama/scripts/ but bash failed during startup
resource: agentmemory://observation/obs_mvmguc87_72adf4c03d72
tags: ["bash startup profile", "cd to missing directory", "shell initialization failure", "terminal command execution", "commandrun"]
timestamp: 2026-10-24T14:00:07.781642+00:00
source: agentmemory
session_id: local-7762db6b731d3fa65e453ad2982e8cfc1a9ccefb688b2780d35974c5f87ca38b
importance: 3
confidence: 1
---
# Summary

The requested directory listing never ran because the shell's startup sequence tried to cd into a non-existent path, /Users/davec/.joe, so command output was empty despite a zero exit code. This points to a misconfigured shell profile or environment that should be fixed before relying on terminal output.

## Facts
- The terminal tool ran a listing command for ~/.hermes/profiles/ollama/scripts/ with stderr redirected and piped through head -30.
- Bash exited with code 0 and no error field, but produced no directory listing output.
- The startup failure was: /opt/homebrew/bin/bash: line 4: cd: /Users/davec/.joe: No such file or directory
- The shell attempts to change to /Users/davec/.joe during initialization, but that directory does not exist.

## Concepts
- bash startup profile
- cd to missing directory
- shell initialization failure
- terminal command execution

## Files
- `~/.hermes/profiles/ollama/scripts/`

_Importance: 3 · Confidence: 1_
