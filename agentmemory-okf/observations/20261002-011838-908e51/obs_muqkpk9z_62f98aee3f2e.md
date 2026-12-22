---
type: Search
title: Searched for "specify" pattern in Hermes CLI Python files
description: Search across *.py in /Users/davec/.hermes/hermes-agent/hermes_cli
resource: agentmemory://observation/obs_muqkpk9z_62f98aee3f2e
tags: ["file search", "kanban specify command", "Hermes CLI", "auto-decompose", "search"]
timestamp: 2026-10-02T06:19:45.764233+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 3
confidence: 1
---
# Summary

A file search was performed for the pattern "specify" across Python files in the Hermes CLI directory. The search returned 208 matches across multiple files, with results truncated. Key findings include the kanban specify command being referenced in diagnostics when auto-decompose is disabled, custom path specification for OpenClaw migration in claw.py, and kanban command availability notes in console_engine.py.

## Facts
- Search pattern: "specify", file_glob: "*.py", path: /Users/davec/.hermes/hermes-agent/hermes_cli
- Total match count: 208 (results truncated, lower bound)
- Matches found in kanban_diagnostics.py referencing "hermes kanban specify" command and auxiliary.triage_specifier
- Matches found in claw.py referencing custom path specification: hermes claw migrate --source /path/to/.openclaw
- Matches found in console_engine.py listing kanban commands unavailable in Hermes Console
- In kanban_diagnostics.py, when auto_decompose is off, triage tasks need hermes kanban specify which uses auxiliary.triage_specifier

## Concepts
- file search
- kanban specify command
- Hermes CLI
- auto-decompose

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_diagnostics.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/claw.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/console_engine.py`

_Importance: 3 · Confidence: 1_
