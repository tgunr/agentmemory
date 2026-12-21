---
type: CommandRun
title: Verified local and remote mirror-okf.sh are identical
description: Compared sizes and MD5 hashes across local and pve.local hosts
resource: agentmemory://observation/obs_mu70f7ap_ed8c06548ade
tags: ["shell script", "API pagination", "cron job", "md5 verification", "remote sync", "AgentMemory export", "OKF bundle", "commandrun"]
timestamp: 2026-09-18T13:44:12.718749+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to compare local and remote copies of mirror-okf.sh. Both files are identical at 6601 bytes with matching MD5 hash ab473b7874e273805b29b8c01141a688, confirming the nightly mirror script is in sync between the local host and pve.local. The script exports the AgentMemory corpus in bounded chunks, transforms it with okf-bridge.py, and commits/pushes into the OKF bundle submodule.

## Facts
- Local file /Volumes/AI/agentmemory-hooks/mirror-okf.sh is 6601 bytes
- Remote file /beta/ai/agentmemory-hooks/mirror-okf.sh on davec@pve.local is 6601 bytes
- Both share MD5 ab473b7874e273805b29b8c01141a688
- Script runs nightly via Hermes cron to mirror AgentMemory into OKF bundle submodule
- Exports corpus via POST /agentmemory/export in chunks of 500 sessions with max 3 retries
- Failure contract prints AUTH_FAILED / EXPORT_FAILED / BRIDGE_FAILED and exits 1
- Success contract prints COMMITTED_AND_PUSHED / COMMITTED_LOCAL_ONLY / NO_CHANGES
- Secret loaded from ~/.agentmemory/.env via AGENTMEMORY_SECRET

## Concepts
- shell script
- API pagination
- cron job
- md5 verification
- remote sync
- AgentMemory export
- OKF bundle

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`
- `~/.agentmemory/.env`
- `/Volumes/AI/agentmemory-hooks/okf-bridge.py`

_Importance: 5 · Confidence: 1_
