---
type: CommandRun
title: Hermes CLI profile command help
description: Located the Hermes executable and reviewed its profile subcommands
resource: agentmemory://observation/obs_muqn3b85_9b7fa37725d3
tags: ["Hermes CLI", "profile management", "command-line interface", "commandrun"]
timestamp: 2026-10-02T07:26:26.449644+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 2
confidence: 1
---
# Summary

The command checked the Hermes binary location and printed help for profile management. This confirms the available profile operations and can guide future profile inspection or configuration.

## Facts
- The hermes executable is at /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes
- hermes profile supports list, use, create, delete, describe, show, alias, rename, purge-identity, migrate-identity, export, import, install, update, and info
- profile describe can read or set a profile description used by the kanban orchestrator
- profile rename on default sets a display name while leaving the profile id unchanged
- The command completed with exit code 0

## Concepts
- Hermes CLI
- profile management
- command-line interface

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 2 · Confidence: 1_
