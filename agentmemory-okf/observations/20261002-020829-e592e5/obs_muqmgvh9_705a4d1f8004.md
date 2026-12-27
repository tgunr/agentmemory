---
type: CommandRun
title: Listed Hermes profiles and root; Kanban env vars empty
description: Inspected ~/.hermes/profiles and ~/.hermes root plus Kanban environment variables
resource: agentmemory://observation/obs_muqmgvh9_705a4d1f8004
tags: ["Hermes profiles", "Kanban environment variables", "directory listing", "commandrun"]
timestamp: 2026-10-02T07:08:59.610639+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 2
confidence: 1
---
# Summary

The command inspected the Hermes profile directories and root home directory. It also checked the Kanban-related environment variables and found all four are empty.

## Facts
- ~/.hermes/profiles contains directories: .deleted, ai, cc, default, designer, ollama, personal, ranch, shop, systems
- HERMES_KANBAN_BOARD, HERMES_KANBAN_DB, HERMES_KANBAN_TASK, and HERMES_KANBAN_HOME are all unset/empty
- ~/.hermes root contains config.yaml, auth.json, .env, .git, profiles, and many runtime/cache files

## Concepts
- Hermes profiles
- Kanban environment variables
- directory listing

## Files
- `~/.hermes/profiles/`
- `~/.hermes/`

_Importance: 2 · Confidence: 1_
