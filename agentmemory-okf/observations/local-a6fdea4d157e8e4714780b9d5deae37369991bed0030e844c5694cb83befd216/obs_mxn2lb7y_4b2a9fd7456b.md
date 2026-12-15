---
type: CommandRun
title: Check nightly OKF consolidation status
description: Inspecting logs and running processes for OKF data pipelines
resource: agentmemory://observation/obs_mxn2lb7y_4b2a9fd7456b
tags: ["data consolidation", "nightly batch processing", "okf_to_agentmemory", "commandrun"]
timestamp: 2026-12-14T09:28:22.798136+00:00
source: agentmemory
session_id: local-a6fdea4d157e8e4714780b9d5deae37369991bed0030e844c5694cb83befd216
importance: 4
confidence: 1
---
# Summary

The command executed a sleep and then retrieved the last 20 lines of the nightly log and current running processes. It confirms the nightly OKF consolidation and indexing scripts are active and successfully processing conversation data.

## Facts
- Loaded 406 conversations from /Users/davec/data/consolidated-okf/raw/chatgpt
- Converted 433/459 items; 26 were empty
- Bundle docs written: 432 to /Users/davec/data/consolidated-okf/bundle
- Unified docs and hermes_sessions count: 1296
- Running processes include nightly_okf_index.sh and okf_to_agentmemory.py

## Concepts
- data consolidation
- nightly batch processing
- okf_to_agentmemory

## Files
- `/Users/davec/data/consolidated-okf/nightly.log`
- `/Users/davec/data/consolidated-okf/bundle`
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`
- `/Users/davec/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 4 · Confidence: 1_
