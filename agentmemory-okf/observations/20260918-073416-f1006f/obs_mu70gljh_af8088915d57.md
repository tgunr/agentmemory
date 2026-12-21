---
type: file_write
title: Wrote mirror-okf.sh AgentMemory mirroring script
description: Nightly cron script exporting local AgentMemory corpus to pve.local OKF bundle
resource: agentmemory://observation/obs_mu70gljh_af8088915d57
tags: ["bash scripting", "API pagination", "AgentMemory export", "data mirroring", "cron job", "ZFS dataset", "HTTP POST authentication", "file_write"]
timestamp: 2026-09-18T13:45:17.834058+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 6
confidence: 1
---
# Summary

A bash script mirror-okf.sh was written to automate nightly mirroring of the local AgentMemory service into the OKF bundle. The script paginates the /agentmemory/export endpoint in bounded chunks to avoid iii invocation timeouts, merges results locally, and streams the merged JSON to pve.local for ZFS bundle building. It defines explicit failure and success output contracts so Hermes cron can surface errors to the user instead of failing silently.

## Facts
- Wrote mirror-okf.sh to /Volumes/AI/agentmemory-hooks/mirror-okf.sh (6324 bytes, verified)
- Script paginates POST /agentmemory/export with ?maxSessions=N&offset=M in 500-session chunks to avoid iii invocation timeout
- Loads AGENTMEMORY_SECRET from ~/.agentmemory/.env for Bearer auth; fails with AUTH_FAILED if missing
- Merges per-page session/observation output into one export blob; global scopes taken from final chunk
- Streams merged JSON to pve.local (davec@pve.local) where mirror-okf-remote.sh builds bundle on ZFS dataset /beta/ai
- Failure contract prints AUTH_FAILED / EXPORT_FAILED / BRIDGE_FAILED and exits 1
- Success contract prints COMMITTED_AND_PUSHED / COMMITTED_LOCAL_ONLY / NO_CHANGES, optionally PARENT_POINTER_BUMPED
- Runs nightly via Hermes cron on mini.local; split-run avoids SMB latency (162-438 ms/file vs ~0.2 ms/file on pve)

## Concepts
- bash scripting
- API pagination
- AgentMemory export
- data mirroring
- cron job
- ZFS dataset
- HTTP POST authentication

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 6 · Confidence: 1_
