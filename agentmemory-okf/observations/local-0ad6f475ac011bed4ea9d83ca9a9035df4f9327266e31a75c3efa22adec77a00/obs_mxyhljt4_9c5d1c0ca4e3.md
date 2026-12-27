---
type: CommandRun
title: Removed proj-demo cache scratch directory
description: execute_code cleanup of glob-matched scratch directories
resource: agentmemory://observation/obs_mxyhljt4_9c5d1c0ca4e3
tags: ["cache cleanup", "scratch directory removal", "commandrun"]
timestamp: 2026-12-22T09:13:56.104228+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 2
confidence: 1
---
# Summary

Executed Python cleanup to delete all scratch directories matching proj-demo.* under the Hermes develop profile cache. One matching directory, proj-demo.QdCu2k, was removed successfully with no errors.

## Facts
- Removed /Users/davec/.hermes/profiles/develop/cache/scratch/proj-demo.QdCu2k
- Command matched /Users/davec/.hermes/profiles/develop/cache/scratch/proj-demo.*
- exit_code 0, duration 0.02 seconds

## Concepts
- cache cleanup
- scratch directory removal

## Files
- `/Users/davec/.hermes/profiles/develop/cache/scratch/proj-demo.QdCu2k`

_Importance: 2 · Confidence: 1_
