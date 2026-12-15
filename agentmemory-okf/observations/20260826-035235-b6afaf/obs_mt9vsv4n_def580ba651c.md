---
type: file_edit
title: Update tq08 command to use tq_switch.sh
description: Modifying ollama profile configuration
resource: agentmemory://observation/obs_mt9vsv4n_def580ba651c
tags: ["shell script orchestration", "YAML configuration", "command abstraction", "file_edit"]
timestamp: 2026-08-26T09:18:28.244430+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

The configuration for the tq08 command was updated to use a unified switch script (tq_switch.sh) instead of the specific tq08.sh script. This aligns the tq08 execution pattern with other tq commands like tq27.

## Facts
- Replaced tq08.sh with tq_switch.sh for both start and stop commands
- Added a leading slash to the /tq08 key in the config
- The command for start now includes the argument '8'

## Concepts
- shell script orchestration
- YAML configuration
- command abstraction

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 5 · Confidence: 1_
