---
type: FileRead
title: Read projects.py implementation details
description: Examining project registry management and CLI parser
resource: agentmemory://observation/obs_mtd9yxor_30e2b58b2db7
tags: ["CLI argument parsing", "argparse subcommands", "machine-parseable markers", "project registry management", "fileread"]
timestamp: 2026-08-28T18:18:24.648063+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 4
confidence: 1
---
# Summary

The user read the tail end of the projects.py script to understand how it manages project registries and handles environment transitions. This reveals how the agent is intended to interact with the tool via machine-parseable markers.

## Facts
- The script includes a mechanism to signal directory changes to agents via a "CD: {path}" marker.
- The `projects` CLI uses `argparse` with subcommands: list, show, create, update, and delete.
- Project creation/update supports metadata: description, category, tags, path, parent, and status.
- The script checks for the existence of an 'AGENTS.md' file within a project path.

## Concepts
- CLI argument parsing
- argparse subcommands
- machine-parseable markers
- project registry management

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 4 · Confidence: 1_
