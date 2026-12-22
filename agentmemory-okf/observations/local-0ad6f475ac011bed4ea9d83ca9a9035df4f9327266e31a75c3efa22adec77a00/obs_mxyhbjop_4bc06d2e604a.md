---
type: CommandRun
title: Hermes CLI projects command not found
description: Terminal check of hermes binary and projects subcommand help
resource: agentmemory://observation/obs_mxyhbjop_4bc06d2e604a
tags: ["CLI command discovery", "hermes agent CLI", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T09:06:09.385363+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to verify the hermes CLI installation and request help for the 'projects' subcommand. The binary exists at a user-local path, but 'projects' is not recognized; the CLI suggested 'project' or 'pets' as alternatives. This reveals the correct subcommand name for project-related operations in the hermes agent CLI.

## Facts
- Executed command: which hermes; hermes projects --help 2>&1 | head -40
- Hermes binary located at: /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes
- 'projects' is not a valid hermes command; CLI suggested 'project' or 'pets'
- Exit code 0, duration 4983ms, no error

## Concepts
- CLI command discovery
- hermes agent CLI
- terminal command execution

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 3 · Confidence: 1_
