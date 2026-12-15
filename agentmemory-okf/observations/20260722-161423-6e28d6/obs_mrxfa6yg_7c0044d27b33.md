---
type: FileRead
title: Read command definitions in hermes_cli
description: Inspecting CommandDef instances in commands.py
resource: agentmemory://observation/obs_mrxfa6yg_7c0044d27b33
tags: ["CLI command definition", "command pattern", "CommandDef", "fileread"]
timestamp: 2026-07-23T11:23:06.804802+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 3
confidence: 1
---
# Summary

The agent is inspecting the CLI command definitions in the hermes_cli module. This helps understand the available user commands and their argument structures.

## Facts
- File contains CommandDef objects used for CLI command registration.
- Commands identified: 'model' (with model/provider/global/session/refresh args), 'codex-runtime' (with aliases), and 'personality'.
- Total lines in file: 2151

## Concepts
- CLI command definition
- command pattern
- CommandDef

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 3 · Confidence: 1_
