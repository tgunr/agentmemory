---
type: CommandRun
title: Bash profile startup fails on missing .joe directory
description: Command read ~/.bash_profile; startup error came from /opt/homebrew/bin/bash line 4
resource: agentmemory://observation/obs_mvtm2twg_90fb7c5b2ce5
tags: ["bash profile initialization", "shell startup errors", "cd failure", "Homebrew bash", "commandrun"]
timestamp: 2026-10-29T14:01:05.245257+00:00
source: agentmemory
session_id: local-f6a0f6f638a2cbebc6857fe6f4c5e48159fc16c64173a5d76e8c8e2c7a0f7506
importance: 3
confidence: 1
---
# Summary

A terminal command to inspect the first 20 lines of ~/.bash_profile produced only a startup error: Homebrew bash attempted to cd into /Users/davec/.joe, which does not exist. The pipeline still exited successfully, so the missing directory did not fail the command but may indicate a broken profile entry.

## Facts
- Ran cat ~/.bash_profile piped to head -20 in a terminal.
- The shell /opt/homebrew/bin/bash reported: cd: /Users/davec/.joe: No such file or directory.
- The error was attributed to line 4 of the bash startup configuration.
- The command pipeline exited with code 0 and had no separate error field.
- The output contained only the startup cd error, with no visible profile contents.

## Concepts
- bash profile initialization
- shell startup errors
- cd failure
- Homebrew bash

## Files
- `/Users/davec/.bash_profile`
- `/Users/davec/.joe`

_Importance: 3 · Confidence: 1_
