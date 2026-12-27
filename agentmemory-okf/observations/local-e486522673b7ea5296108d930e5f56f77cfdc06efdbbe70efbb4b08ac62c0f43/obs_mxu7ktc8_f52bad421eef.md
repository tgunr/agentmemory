---
type: CommandRun
title: Resumed and updated two Hermes OKF cron jobs
description: Nightly maintenance jobs edited to run OKF mirror and AgentMemory consolidation scripts
resource: agentmemory://observation/obs_mxu7ktc8_f52bad421eef
tags: ["Hermes cron scheduling", "OKF knowledge bundle", "AgentMemory indexing", "nightly maintenance scripts", "conversation session export", "gzip archive", "shell scripting", "commandrun"]
timestamp: 2026-12-19T09:22:20.936626+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 6
confidence: 1
---
# Summary

Two overnight Hermes cron jobs were resumed and their prompts rewritten to invoke the OKF mirror and nightly consolidation scripts. The mirror produces a plain-text OKF bundle from ~/.hermes/state.db, while the index rebuilds ~/data/okf and feeds new conversations into local AgentMemory. Both jobs are scheduled just after 03:00 and return exit 0 on success.

## Facts
- Resumed cron job hermes-conversations-okf-mirror (4b310d35c4fd), schedule 0 3 * * * (03:00), workdir /home/davec, skills: none.
- Resumed cron job nightly-okf-index (df2ba22a5941), schedule 17 3 * * * (03:17), workdir /home/davec, skill: kilo-agentmemory-integration.
- Updated mirror prompt to run bash /home/davec/.hermes/scripts/hermes-okf-mirror.sh; it exports ~/.hermes/state.db conversation sessions into a plain-text OKF bundle at ~/data/okf/hermes/bundle and creates a dated gzip archive, exits 0 on success with a status line starting OKF_MIRROR_OK (or EXPORT_FAILED on hard failure).
- Updated index prompt to run bash /home/davec/.hermes/scripts/nightly_okf_index.sh; it rebuilds the unified Kilo+Hermes conversation bundle under ~/data/okf and indexes new/changed conversations into local AgentMemory at http://127.0.0.1:3111, then shows the last 15 lines of ~/data/okf/nightly.log and reports indexed/skipped/failed counts.
- Command exited 0 with no errors; duration 19692 ms.

## Concepts
- Hermes cron scheduling
- OKF knowledge bundle
- AgentMemory indexing
- nightly maintenance scripts
- conversation session export
- gzip archive
- shell scripting

## Files
- `/home/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`
- `/home/davec/.hermes/state.db`
- `/home/davec/data/okf/hermes/bundle`
- `/home/davec/data/okf/nightly.log`

_Importance: 6 · Confidence: 1_
