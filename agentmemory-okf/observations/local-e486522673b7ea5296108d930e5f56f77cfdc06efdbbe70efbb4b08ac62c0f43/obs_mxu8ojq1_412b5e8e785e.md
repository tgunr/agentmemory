---
type: CommandRun
title: Inspect nightly OKF index script section
description: Viewed lines 30-45 of the nightly OKF index script
resource: agentmemory://observation/obs_mxu8ojq1_412b5e8e785e
tags: ["nightly OKF index", "basic-memory notes", "AM session summaries", "commandrun"]
timestamp: 2026-12-19T09:53:14.713750+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 3
confidence: 1
---
# Summary

The inspected section shows the nightly job delegating AM session summary distillation to a Python script and logging its exit status. This is routine operational context for how basic-memory notes are generated.

## Facts
- The script section labels step 3 as distilling AM session summaries into human-readable basic-memory notes.
- The step is described as idempotent by AM session id.
- It runs python3 $HOME/.hermes/scripts/am_to_basic_memory.py and appends output to $LOG.
- It then appends exit=$? to $LOG.

## Concepts
- nightly OKF index
- basic-memory notes
- AM session summaries

## Files
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`
- `/home/davec/.hermes/scripts/am_to_basic_memory.py`

_Importance: 3 · Confidence: 1_
