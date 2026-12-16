---
type: file_edit
title: Update protected processes in mini-suspend.sh
description: Adding iTerm2 to the protected process list
resource: agentmemory://observation/obs_mta54u1u_c6f1098aa05a
tags: ["shell script", "process protection", "bash", "file_edit"]
timestamp: 2026-08-26T13:39:43.263671+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 0.9
---
# Summary

The script mini-suspend.sh was updated to include iTerm2 in the list of protected processes. This prevents the script from suspending or interfering with the iTerm2 terminal application.

## Facts
- Modified /Users/davec/.hermes/scripts/mini-suspend.sh
- Updated PROTECTED variable from "Hermes|Finder" to "Hermes|Finder|iTerm2"

## Concepts
- shell script
- process protection
- bash

## Files
- `/Users/davec/.hermes/scripts/mini-suspend.sh`

_Importance: 5 · Confidence: 0.9_
