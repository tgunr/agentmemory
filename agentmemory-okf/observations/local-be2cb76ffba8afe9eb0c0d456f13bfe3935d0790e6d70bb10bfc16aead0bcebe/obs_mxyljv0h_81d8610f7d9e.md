---
type: CommandRun
title: hermes kanban boards CLI help inspected
description: Ran hermes kanban boards --help and set-default-workdir --help via terminal
resource: agentmemory://observation/obs_mxyljv0h_81d8610f7d9e
tags: ["hermes CLI kanban boards", "set-default-workdir", "CLI help output", "commandrun"]
timestamp: 2026-12-22T11:04:35.777597+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

Inspected the hermes CLI kanban boards help to understand board management commands and the set-default-workdir subcommand. This confirms boards provide isolated task queues with their own databases and workspaces, and that set-default-workdir takes a slug and optional absolute path.

## Facts
- Hermes binary path: /home/davec/.hermes/hermes-agent/.hermes/bin/hermes
- Command exited with code 0, status ok, no error
- Board subcommands: list/ls, create/new, rm/remove/delete, switch/use, show/current, rename, set-default-workdir, export, import
- Boards isolate work streams into separate DBs, workspaces, and dispatcher loops; first board is 'default'
- set-default-workdir syntax: hermes kanban boards set-default-workdir [-h] slug [path]; omitting path clears the default

## Concepts
- hermes CLI kanban boards
- set-default-workdir
- CLI help output

## Files
- `/home/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 3 · Confidence: 1_
