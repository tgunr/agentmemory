---
type: CommandRun
title: Verify Ring Camera download environment
description: Diagnostic script execution for ring-camera automation
resource: agentmemory://observation/obs_mv2mh4ub_c5a1c091adca
tags: ["environment variable configuration", "node.js execution", "shell script syntax check", "ring-client-api", "commandrun"]
timestamp: 2026-10-10T16:42:25.856312+00:00
source: agentmemory
session_id: 20261010_112653_d317e3
importance: 5
confidence: 1
---
# Summary

The user ran a diagnostic script to check the integrity of the ring-camera toolset. While all required files exist, the node script fails because the RING_REFRESH_TOKEN environment variable is missing, despite the token file being present on disk.

## Facts
- Shell scripts 'download-barn-incidents.sh' and 'fix-downloads.sh' passed syntax checks.
- Essential files (.ring-refresh-token, ring-download.mjs, package.json, ring-downloads, Barn Video) are present.
- Execution of 'node ring-download.mjs --list-cameras' failed with exit code 1.
- Failure cause: RING_REFRESH_TOKEN environment variable is not set in the current session.

## Concepts
- environment variable configuration
- node.js execution
- shell script syntax check
- ring-client-api

## Files
- `/Users/davec/Documents/Eviction/ring-camera/download-barn-incidents.sh`
- `/Users/davec/Documents/Eviction/ring-camera/fix-downloads.sh`
- `/Users/davec/Documents/Eviction/ring-camera/ring-download.mjs`
- `/Users/davec/Documents/Eviction/ring-camera/.ring-refresh-token`

_Importance: 5 · Confidence: 1_
