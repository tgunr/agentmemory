---
type: CommandRun
title: Locate hermes CLI and list ~/.hermes/ directory contents
description: Terminal command to find hermes installation path and inspect user hermes data directory
resource: agentmemory://observation/obs_muqkp5b0_8636b6a087fc
tags: ["hermes CLI", "~/.hermes/ application directory", "pyenv shims", "commandrun"]
timestamp: 2026-10-02T06:19:26.361583+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 4
confidence: 1
---
# Summary

The agent ran a terminal command to locate the hermes CLI installation and list the contents of the ~/.hermes/ data directory. The hermes executable was resolved through pyenv shims, and the directory listing revealed an extensive application state including databases, configs, credentials, caches, and logs.

## Facts
- Hermes executable found at /Users/davec/.pyenv/shims/hermes
- ~/.hermes/ contains config.yaml, auth.json, state.db, kanban.db, sessions.db, and many application files
- Directory listing includes logs, plugins, skills, memories, vault, credentials, mcp-tokens, backups, cache, and runtime directories
- Command exit code was 0 with no error output

## Concepts
- hermes CLI
- ~/.hermes/ application directory
- pyenv shims

## Files
- `/Users/davec/.pyenv/shims/hermes`
- `~/.hermes/`

_Importance: 4 · Confidence: 1_
