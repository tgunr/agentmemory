---
type: CommandRun
title: Inspected data dirs, himalaya availability, and cron job prompts
description: Terminal check on pve.local verifying OKF/Hermes setup and job definitions
resource: agentmemory://observation/obs_mxw15bj6_d6c95c9f81c0
tags: ["cron jobs", "OKF mirror", "Hermes conversations", "AgentMemory consolidation", "symlink data directory", "pve.local", "commandrun"]
timestamp: 2026-12-20T15:57:52.674915+00:00
source: agentmemory
session_id: local-ca205adfacb8b0a8496dea85f8457e1da3046e11f4abf4515d3c6565fb33d41a
importance: 4
confidence: 1
---
# Summary

A terminal inspection command confirmed the /home/davec/data symlink to /alpha/data, verified required OKF subdirectories exist, and noted himalaya is unavailable on pve.local. It then printed prompts from four cron jobs stored in /home/davec/.hermes/cron/jobs.json, covering OKF mirroring, Hermes conversation export, and nightly AgentMemory indexing, along with macOS Reminders limitations and AgentMemory service restart guidance.

## Facts
- /home/davec/data is a symlink to /alpha/data
- Directories /home/davec/data/okf, /home/davec/data/okf/bundle, and /home/davec/data/okf/hermes exist
- himalaya is NOT installed on pve.local
- Job prompts read from /home/davec/.hermes/cron/jobs.json for IDs: 6be6f050b670, 9dfd463ca7d0, 4b310d35c4fd, df2ba22a5941
- Job 6be6f050b670 "Daily Unfinished-Session Audit" is managed by no_agent script; prompt unused; Reminders write-back uses osascript only on Mac mini.local
- Job 9dfd463ca7d0 "agentmemory-okf-mirror" runs bash /beta/ai/agentmemory-hooks/mirror-okf.sh and reports statuses like COMMITTED_AND_PUSHED or EXPORT_FAILED/BRIDGE_FAILED
- Job 4b310d35c4fd "hermes-conversations-okf-mirror" runs bash /home/davec/.hermes/scripts/hermes-okf-mirror.sh to export ~/.hermes/state.db to OKF bundle
- Job df2ba22a5941 "nightly-okf-index" runs bash /home/davec/.hermes/scripts/nightly_okf_index.sh and indexes conversations into AgentMemory at http://127.0.0.1:3111
- AgentMemory REST service restart command: systemctl --user restart mcp-agentmemory.service

## Concepts
- cron jobs
- OKF mirror
- Hermes conversations
- AgentMemory consolidation
- symlink data directory
- pve.local

## Files
- `/home/davec/.hermes/cron/jobs.json`
- `/home/davec/data`
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`
- `/home/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 4 · Confidence: 1_
