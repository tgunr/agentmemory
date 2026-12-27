---
type: Error
title: hermes kanban list command failed; no .db files under kanban dir
description: Attempted to locate kanban database and list items via CLI
resource: agentmemory://observation/obs_mupx8zla_773a3f568711
tags: ["kanban CLI", "hermes subcommand discovery", "error"]
timestamp: 2026-10-01T19:23:01.292827+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

Code walked the kanban directory for SQLite databases and found none, then invoked the hermes CLI kanban list command which failed with a usage error indicating the subcommand syntax is invalid. The kanban data location and correct CLI invocation still need to be determined.

## Facts
- No .db files found under /Users/davec/.hermes/kanban (directory walk returned nothing)
- `hermes kanban list --limit 200` exited with argparse usage error
- hermes CLI does not recognize `kanban` as a subcommand in this invocation

## Concepts
- kanban CLI
- hermes subcommand discovery

## Files
- `/Users/davec/.hermes/kanban`

_Importance: 4 · Confidence: 1_
