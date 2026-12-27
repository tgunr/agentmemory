---
type: CommandRun
title: Check himalaya local directories and sync subcommand
description: Probed for existing himalaya state and sync support
resource: agentmemory://observation/obs_mx7fvhj8_5742af862f56
tags: ["himalaya CLI", "email sync", "commandrun"]
timestamp: 2026-12-03T10:55:53.732180+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 2
confidence: 1
---
# Summary

Checked for existing himalaya data/cache/config directories and attempted to get help for a sync subcommand. None of the expected directories exist, and the installed himalaya version does not support sync, indicating no local himalaya state and that syncing must be handled differently.

## Facts
- ~/.local/share/himalaya/ does not exist
- ~/.cache/himalaya/ does not exist
- ~/.himalaya/ does not exist
- himalaya CLI has no 'sync' subcommand (unrecognized subcommand)

## Concepts
- himalaya CLI
- email sync

_Importance: 2 · Confidence: 1_
