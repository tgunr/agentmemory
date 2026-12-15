---
type: discovery
title: Disk usage inspection of .cache and .hermes
description: Analyzing home directory cache and project metadata
resource: agentmemory://observation/obs_mxohw63l_45bd9739fb37
tags: ["disk usage", "cache management", "macOS", "directory audit", "discovery"]
timestamp: 2026-12-15T09:24:29.793050+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 3
confidence: 1
---
# Summary

The user executed a Python script to perform a disk usage audit of the .cache and .hermes directories. This reveals significant storage consumption in specific cache folders and retired/backup files within the .hermes project directory.

## Facts
- .cache/imgtagplus and .cache/whisper are significant at 2.5G each
- .hermes/_retired contains 3.2G of data
- .hermes/backups contains 805M of data
- .hermes/.git directory is 1.3G
- The system is running macOS 27.0

## Concepts
- disk usage
- cache management
- macOS
- directory audit

## Files
- `/Users/davec/.cache`
- `/Users/davec/.hermes`

_Importance: 3 · Confidence: 1_
