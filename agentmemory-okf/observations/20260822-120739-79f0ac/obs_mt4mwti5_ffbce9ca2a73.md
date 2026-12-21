---
type: CommandRun
title: Hermes-agent project root lacks src directory
description: Terminal command listing ~/.hermes/hermes-agent contents
resource: agentmemory://observation/obs_mt4mwti5_ffbce9ca2a73
tags: ["Python project structure", "directory listing", "hermes-agent", "commandrun"]
timestamp: 2026-08-22T17:10:45.337902+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 3
confidence: 1
---
# Summary

The agent attempted to locate Python files under a src/ subdirectory in the hermes-agent project, but no src directory exists. Instead, Python modules live directly at the project root, revealing a flat repository layout with numerous top-level packages and configuration files.

## Facts
- Command executed in ~/.hermes/hermes-agent
- find src -name "*.py" failed because src directory does not exist
- Python files such as cli.py, batch_runner.py, and hermes_state.py reside directly in the project root
- Root contains subdirectories including agent, apps, docker, evals, hermes, plugins, providers, skills, tests, tools, and web

## Concepts
- Python project structure
- directory listing
- hermes-agent

## Files
- `~/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
