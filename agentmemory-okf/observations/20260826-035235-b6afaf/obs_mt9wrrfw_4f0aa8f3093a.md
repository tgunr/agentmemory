---
type: CommandRun
title: Hermes CLI files located; uplauncher not found
description: Searched /Users/davec/.hermes for CLI structure and uplauncher references
resource: agentmemory://observation/obs_mt9wrrfw_4f0aa8f3093a
tags: ["Hermes CLI", "uplauncher", "file search", "commandrun"]
timestamp: 2026-08-26T09:45:36.425370+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

Ran find and grep commands to locate Hermes CLI files and search for uplauncher references. Found the CLI structure under hermes-agent but confirmed uplauncher does not appear in the codebase.

## Facts
- Hermes CLI directory: /Users/davec/.hermes/hermes-agent/hermes_cli
- commands.py: /Users/davec/.hermes/hermes-agent/hermes_cli/commands.py
- Tests directory: /Users/davec/.hermes/hermes-agent/tests/hermes_cli
- "uplauncher" not found in any .py or .md files under /Users/davec/.hermes

## Concepts
- Hermes CLI
- uplauncher
- file search

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli`

_Importance: 3 · Confidence: 1_
