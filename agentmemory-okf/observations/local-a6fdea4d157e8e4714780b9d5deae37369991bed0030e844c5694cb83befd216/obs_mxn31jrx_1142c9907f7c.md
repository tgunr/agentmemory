---
type: CommandRun
title: System Process and Port Audit
description: Checking worker status and data bundle state
resource: agentmemory://observation/obs_mxn31jrx_1142c9907f7c
tags: ["process monitoring", "port listening", "data pipeline", "nightly indexing", "commandrun"]
timestamp: 2026-12-14T09:41:00.381532+00:00
source: agentmemory
session_id: local-a6fdea4d157e8e4714780b9d5deae37369991bed0030e844c5694cb83befd216
importance: 4
confidence: 1
---
# Summary

The system status was audited to verify the execution of the nightly indexing scripts and the AM worker. All expected processes (bash script, python converter, and node worker) are active, and the data bundle contains recent markdown files.

## Facts
- Process 68411 is running nightly_okf_index.sh (bash)
- Process 68933 is running okf_to_agentmemory.py (python3) targeting /Users/davec/data/consolidated-okf/bundle
- The AM worker (dist/index.mjs) is running with PID 83349
- Port 3111 is being listened to by PID 83311
- Bundle directory contains multiple .md files updated at 03:26 on Dec 14

## Concepts
- process monitoring
- port listening
- data pipeline
- nightly indexing

## Files
- `/Users/davec/data/consolidated-okf/bundle`

_Importance: 4 · Confidence: 1_
