---
type: file_edit
title: Update tq08 execution commands
description: Redirecting tq08 commands from tq08.sh to tq_switch.sh
resource: agentmemory://observation/obs_mt9vswqj_c1f30fd28eec
tags: ["configuration management", "process orchestration", "bash scripting", "YAML config", "file_edit"]
timestamp: 2026-08-26T09:18:30.328505+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

Modified the hermes profile configuration to use a new switching script (tq_switch.sh) instead of the direct tq08.sh script for managing tq08 processes. This likely centralizes process management via the switch script.

## Facts
- The command for tq08 was changed from 'bash .../tq08.sh start' to 'bash .../tq_switch.sh 8'
- The command for tq08-stop was changed from 'bash .../tq08.sh stop' to 'bash .../tq_switch.sh stop'
- Target file is the development profile configuration for hermes

## Concepts
- configuration management
- process orchestration
- bash scripting
- YAML config

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
