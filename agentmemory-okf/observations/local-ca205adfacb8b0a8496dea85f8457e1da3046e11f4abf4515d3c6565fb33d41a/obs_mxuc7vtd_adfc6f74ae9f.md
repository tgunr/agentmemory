---
type: CommandRun
title: Inspected Hermes cron jobs and OKF mirror paths
description: Ran Python heredoc to query jobs.json and check referenced script/file existence
resource: agentmemory://observation/obs_mxuc7vtd_adfc6f74ae9f
tags: ["Hermes cron jobs", "OKF mirror", "AgentMemory", "unfinished session audit", "shared skills sync", "macOS Reminders write-back", "cron jobs", "OKFミラー", "commandrun"]
timestamp: 2026-12-19T11:32:15.697729+00:00
source: agentmemory
session_id: local-ca205adfacb8b0a8496dea85f8457e1da3046e11f4abf4515d3c6565fb33d41a
importance: 5
confidence: 1
---
# Summary

A terminal command inspected six Hermes cron jobs from /home/davec/.hermes/cron/jobs.json, printing their names, scripts, and prompt previews. It then verified existence of six referenced paths and grepped ~/.hermes/config.yaml for MCP servers using agentmemory hooks. The output confirms several OKF mirror and audit jobs exist with their scripts present, while two data directories are missing.

## Facts
- Command ran via terminal with duration_ms 1707, status ok, exit_code 0, no error
- Job 6be6f050b670 "Daily Unfinished-Session Audit" uses script unfinished_session_audit.py; macOS Reminders write-back (osascript) only works on mini.local, skipped on pve.local
- Job 9dfd463ca7d0 "agentmemory-okf-mirror" runs bash /beta/ai/agentmemory-hooks/mirror-okf.sh
- Job 4b310d35c4fd "hermes-conversations-okf-mirror" runs bash /home/davec/.hermes/scripts/hermes-okf-mirror.sh, exports ~/.hermes/state.db to ~/data/okf/hermes/bundle
- Job df2ba22a5941 "nightly-okf-index" runs bash /home/davec/.hermes/scripts/nightly_okf_index.sh, indexes to local AgentMemory at http://127.0.0.1:3111
- Job 416d80c0427d "shared-skills-sync" uses script sync-shared-skills.sh
- EXISTS: /home/davec/.hermes/scripts/hermes-okf-mirror.sh, nightly_okf_index.sh, /beta/ai/agentmemory-hooks/mirror-okf.sh, /home/davec/.hermes/scripts/sync-shared-skills.sh
- MISSING: /home/davec/data/hermes-okf, /home/davec/data/consolidated-okf
- Command was auto-approved by a saved 'always' approval for script execution via heredoc

## Concepts
- Hermes cron jobs
- OKF mirror
- AgentMemory
- unfinished session audit
- shared skills sync
- macOS Reminders write-back
- cron jobs
- OKFミラー

## Files
- `/home/davec/.hermes/cron/jobs.json`
- `/home/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`
- `/home/davec/.hermes/scripts/sync-shared-skills.sh`
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`
- `/home/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
