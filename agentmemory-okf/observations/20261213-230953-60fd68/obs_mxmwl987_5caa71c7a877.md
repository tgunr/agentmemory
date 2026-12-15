---
type: CommandRun
title: Archive empty Hermes profiles
description: Cleanup of unused profile skeletons
resource: agentmemory://observation/obs_mxmwl987_5caa71c7a877
tags: ["profile management", "directory cleanup", "Hermes profiles", "commandrun"]
timestamp: 2026-12-14T06:40:22.519994+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 3
confidence: 1
---
# Summary

A shell script was executed to clean up the Hermes environment by moving empty profile directories to a retired storage location. This prevents clutter in the active profiles directory while preserving the skeleton structure.

## Facts
- Moved 'ai', 'cc', and 'designer' profiles from ~/.hermes/profiles/ to ~/.hermes/_retired/ with a timestamp suffix
- The profiles identified were empty skeletons
- Remaining active profiles are: default, ollama, and systems

## Concepts
- profile management
- directory cleanup
- Hermes profiles

## Files
- `/Users/davec/.hermes/profiles/ai`
- `/Users/davec/.hermes/profiles/cc`
- `/Users/davec/.hermes/profiles/designer`

_Importance: 3 · Confidence: 1_
