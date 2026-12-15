---
type: CommandRun
title: Inspect Nightly OKF Indexing Scripts
description: Verify existence and logic of Hermes automation scripts
resource: agentmemory://observation/obs_mu59ccy9_0dfe9ccdbce6
tags: ["idempotent pipelines", "data orchestration", "AgentMemory indexing", "OKF (Open Knowledge Format)", "commandrun"]
timestamp: 2026-09-17T08:18:24.270613+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260917_031752
importance: 5
confidence: 1
---
# Summary

The user inspected the Hermes automation scripts to understand how conversation data is consolidated and indexed into AgentMemory. The nightly script runs a multi-step pipeline involving Python scripts for data transformation and indexing.

## Facts
- Three key scripts exist: nightly_okf_index.sh, okf_to_agentmemory.py, and consolidate_conversations.py
- nightly_okf_index.sh orchestrates a pipeline: conversation consolidation, external platform adaptation (ChatGPT/Abacus), AgentMemory indexing, and basic-memory distillation
- The process is designed to be idempotent using content hashes and session IDs
- Logs are stored in $HOME/data/consolidated-okf/nightly.log

## Concepts
- idempotent pipelines
- data orchestration
- AgentMemory indexing
- OKF (Open Knowledge Format)

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`
- `/Users/davec/.hermes/scripts/okf_to_agentmemory.py`
- `/Users/davec/.hermes/scripts/consolidate_conversations.py`

_Importance: 5 · Confidence: 1_
