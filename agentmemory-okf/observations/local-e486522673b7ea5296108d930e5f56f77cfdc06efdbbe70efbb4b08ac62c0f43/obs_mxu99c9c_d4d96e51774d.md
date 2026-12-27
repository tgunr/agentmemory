---
type: CommandRun
title: Check okf_to_agentmemory process and indexed doc count
description: Verified running memory-indexing script and document count before stopping
resource: agentmemory://observation/obs_mxu99c9c_d4d96e51774d
tags: ["process monitoring", "indexed documents", "agent memory", "okf_to_agentmemory", "script execution approval", "commandrun"]
timestamp: 2026-12-19T10:09:24.816247+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 4
confidence: 1
---
# Summary

Checked whether the okf_to_agentmemory memory indexing script was still running and counted indexed documents before stopping. Found the script running for over 15 hours processing a bundle at /home/davec/data/okf/bu, with 450 documents indexed in /home/davec/data/okf/indexed.json. The command executed successfully (exit code 0) and was auto-approved under an existing 'always' approval for script execution via -c flag.

## Facts
- okf_to_agentmemory.py running as PID 2709955 for 15:07, processing bundle /home/davec/data/okf/bu
- 450 indexed documents in /home/davec/data/okf/indexed.json before stop
- Command exit code 0, no error, duration 410ms
- Command auto-approved via existing 'always' approval for script execution via -c flag

## Concepts
- process monitoring
- indexed documents
- agent memory
- okf_to_agentmemory
- script execution approval

## Files
- `/home/davec/.hermes/scripts/okf_to_agentmemory.py`
- `/home/davec/data/okf/indexed.json`
- `/home/davec/data/okf/bu`

_Importance: 4 · Confidence: 1_
