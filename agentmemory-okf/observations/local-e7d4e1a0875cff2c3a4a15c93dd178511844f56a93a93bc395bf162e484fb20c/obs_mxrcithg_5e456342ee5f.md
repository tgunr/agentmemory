---
type: FileRead
title: Read nightly OKF indexing script
description: /Users/davec/.hermes/scripts/nightly_okf_index.sh
resource: agentmemory://observation/obs_mxrcithg_5e456342ee5f
tags: ["OKF bundle", "AgentMemory indexing", "idempotent data pipeline", "conversation consolidation", "fileread"]
timestamp: 2026-12-17T09:17:27.364191+00:00
source: agentmemory
session_id: local-e7d4e1a0875cff2c3a4a15c93dd178511844f56a93a93bc395bf162e484fb20c
importance: 5
confidence: 1
---
# Summary

The user inspected the nightly automation script which orchestrates the consolidation, conversion, and indexing of conversation data into AgentMemory and basic-memory notes. This script is critical for maintaining the unified knowledge base.

## Facts
- The script rebuilds a unified OKF bundle from Kilo tasks and Hermes state.db.
- It includes adapters for ChatGPT and Abacus to OKF conversion.
- It indexes the bundle into AgentMemory using content hashes for idempotency.
- It distills AgentMemory session summaries into basic-memory notes.
- Logs are written to $HOME/data/consolidated-okf/nightly.log.

## Concepts
- OKF bundle
- AgentMemory indexing
- idempotent data pipeline
- conversation consolidation

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
