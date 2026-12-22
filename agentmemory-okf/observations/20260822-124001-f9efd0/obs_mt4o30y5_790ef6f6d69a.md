---
type: CommandRun
title: Explored hermes sessions and migrate CLI help output
description: Ran hermes sessions --help and hermes migrate --help to inspect available subcommands
resource: agentmemory://observation/obs_mt4o30y5_790ef6f6d69a
tags: ["CLI subcommand help", "hermes sessions", "hermes migrate", "SQLite session store", "commandrun"]
timestamp: 2026-08-22T17:43:34.537651+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to display help for hermes sessions and hermes migrate subcommands. The sessions command provides extensive session store management including archive, prune, optimize, repair, and browse functions, while migrate focuses on config.yaml updates for retired xAI models. This output documents the available CLI surface for session maintenance and model migration.

## Facts
- hermes sessions manages a SQLite session store with subcommands: list, export, delete, prune, archive, optimize, clean-markers, optimize-storage, repair, repair-routing, recover, stats, rename, pin, unpin, pinned, retitle-skills, browse, import
- hermes migrate diagnoses/rewrites config.yaml to replace retired models or deprecated settings
- hermes migrate supports an xai subcommand for migrating xAI models scheduled for retirement on May 15, 2026
- Command ran in /Users/davec with exit code 0

## Concepts
- CLI subcommand help
- hermes sessions
- hermes migrate
- SQLite session store

## Files
- `/Users/davec`

_Importance: 4 · Confidence: 1_
