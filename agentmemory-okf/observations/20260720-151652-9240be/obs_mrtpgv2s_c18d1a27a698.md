---
type: CommandRun
title: Verify compiled dist has 120000 timeout and env var, restart launchd service
description: Confirmed proxy timeout change in built bundle; launchd restart hit I/O error
resource: agentmemory://observation/obs_mrtpgv2s_c18d1a27a698
tags: ["proxy timeout", "launchd service restart", "dist verification", "commandrun"]
timestamp: 2026-07-20T20:57:09.456312+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

The built dist bundle was verified to contain the new 120000ms proxy timeout and the AGENTMEMORY_PROXY_TIMEOUT_MS env var, with the old 10000ms patterns removed. The launchd service restart failed with an I/O error, so the service may still be running the previous version; a manual restart or bootstrap as root may be needed.

## Facts
- grep found 1 occurrence of "120000" in dist/index.mjs
- grep found 0 occurrences of old 10000ms timeout patterns in dist/index.mjs
- grep found 1 occurrence of "AGENTMEMORY_PROXY_TIMEOUT_MS" in dist/index.mjs
- launchctl kickstart -k failed with "Load failed: 5: Input/output error"
- launchctl unload/load sequence also failed with same I/O error
- Command exited 0 because errors were redirected to stdout/stderr without failing the chain

## Concepts
- proxy timeout
- launchd service restart
- dist verification

## Files
- `dist/index.mjs`

_Importance: 4 · Confidence: 1_
