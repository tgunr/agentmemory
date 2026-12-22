---
type: CommandRun
title: Inspected cron jobs, Hermes scripts, and ~/data symlink
description: Terminal command run as user davec; exit code 0
resource: agentmemory://observation/obs_mxuc83u9_40570becd6b9
tags: ["cron jobs", "shell scripts", "symlink", "Hermes mirror", "OKF index", "commandrun"]
timestamp: 2026-12-19T11:32:26.097060+00:00
source: agentmemory
session_id: local-ca205adfacb8b0a8496dea85f8457e1da3046e11f4abf4515d3c6565fb33d41a
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the Hermes cron job registry, grepped path variables from two shell scripts, and confirmed ~/data points to /alpha/data. This reveals the mirror and nightly index pipeline paths used by the OKF/Hermes automation.

## Facts
- 9 cron jobs listed from /home/davec/.hermes/cron/jobs.json, including Daily Unfinished-Session Audit, agentmemory-okf-mirror, hermes-conversations-okf-mirror, nightly-okf-index
- ~/.hermes/scripts/hermes-okf-mirror.sh defines OUT=$HOME/data/okf/hermes/bundle, SCRIPT=$HOME/.hermes/scripts/hermes_conversation_export.py, LOG_DIR=$HOME/data/okf/hermes
- ~/.hermes/scripts/nightly_okf_index.sh defines LOG=$HOME/data/okf/nightly.log and runs okf_to_agentmemory.py --bundle $HOME/data/okf/bundle
- /home/davec/data is a symlink to /alpha/data
- Command was auto-approved via a saved 'always' approval for script execution via -e/-c flag

## Concepts
- cron jobs
- shell scripts
- symlink
- Hermes mirror
- OKF index

## Files
- `/home/davec/.hermes/cron/jobs.json`
- `/home/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`
- `/home/davec/data`

_Importance: 5 · Confidence: 1_
