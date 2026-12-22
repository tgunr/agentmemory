---
type: CommandRun
title: Failed perl directory creation with bash cd error
description: perl mkdir command for /Users/davec/.joe returned exit code 126
resource: agentmemory://observation/obs_mw0ti88q_e52cee976705
tags: ["directory creation", "shell exit codes", "perl one-liner", "commandrun"]
timestamp: 2026-11-03T15:03:24.213685+00:00
source: agentmemory
session_id: local-32a66f7a3907749a1297cf0c191e7dda2a6b230f3349a1cd167fdd6447ab42a8
importance: 3
confidence: 1
---
# Summary

A perl one-liner intended to create directory /Users/davec/.joe failed with exit code 126. Instead of a perl error, bash reported attempting to cd into /Users/davec/.joe, which does not exist, suggesting shell startup interference or unexpected path handling during execution.

## Facts
- Command executed: perl -e 'mkdir "/Users/davec/.joe"' 2&>1 | tail -2
- Exit code: 126
- Error message: /opt/homebrew/bin/bash: line 4: cd: /Users/davec/.joe: No such file or directory
- Target directory path: /Users/davec/.joe

## Concepts
- directory creation
- shell exit codes
- perl one-liner

## Files
- `/Users/davec/.joe`

_Importance: 3 · Confidence: 1_
