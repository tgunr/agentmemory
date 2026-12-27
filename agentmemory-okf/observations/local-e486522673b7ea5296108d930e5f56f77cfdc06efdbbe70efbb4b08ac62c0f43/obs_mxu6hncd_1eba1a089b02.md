---
type: CommandRun
title: Inspected disabled Hermes cron jobs via python -c
description: Read /home/davec/.hermes/cron/jobs.json and printed prompts for two job IDs
resource: agentmemory://observation/obs_mxu6hncd_1eba1a089b02
tags: ["cron jobs", "OKF bundle", "hermes-okf-mirror.sh", "nightly_okf_index.sh", "AgentMemory port 3111", "state.db export", "commandrun"]
timestamp: 2026-12-19T08:51:53.581405+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 3
confidence: 1
---
# Summary

A terminal command used python3 -c to load the Hermes cron jobs JSON and print the full prompts for job IDs 4b310d35c4fd and df2ba22a5941. Both scheduled jobs are currently disabled. The output documents two nightly maintenance workflows: an OKF mirror export of conversation state to a dated gzip bundle, and an OKF-to-AgentMemory consolidation that indexes conversations locally on port 3111.

## Facts
- Command ran with exit_code 0 and no error; duration 210 ms
- Job 4b310d35c4fd "hermes-conversations-okf-mirror" is enabled=False; runs /Users/davec/.hermes/scripts/hermes-okf-mirror.sh nightly to export ~/.hermes/state.db sessions to /Users/davec/data/hermes-okf/bundle plus a dated gzip archive; prints OKF_MIRROR_OK or EXPORT_FAILED
- Job df2ba22a5941 "nightly-okf-index" is enabled=False; runs /Users/davec/.hermes/scripts/nightly_okf_index.sh via bash to rebuild Kilo+Hermes bundle and index new/changed conversations into AgentMemory on port 3111; reports indexed/skipped/failed counts from last 15 lines of /Users/davec/data/consolidated-okf/nightly.log
- Paths mix Linux (/home/davec) and macOS (/Users/davec) indicating cross-platform environment

## Concepts
- cron jobs
- OKF bundle
- hermes-okf-mirror.sh
- nightly_okf_index.sh
- AgentMemory port 3111
- state.db export

## Files
- `/home/davec/.hermes/cron/jobs.json`
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`
- `/Users/davec/data/hermes-okf/bundle`
- `/Users/davec/data/consolidated-okf/nightly.log`
- `/home/davec/.hermes/state.db`

_Importance: 3 · Confidence: 1_
