---
type: CommandRun
title: OKF pipeline status check: 2 indexed docs, 2 scripts running
description: Diagnostic check of /home/davec OKF index and background processes
resource: agentmemory://observation/obs_mxu7pvio_439ef6bb2506
tags: ["OKF indexing pipeline", "background process monitoring", "shell diagnostic commands", "commandrun"]
timestamp: 2026-12-19T09:26:17.040144+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 2
confidence: 1
---
# Summary

The user ran a diagnostic to check the OKF knowledge-base indexing pipeline: it confirmed indexed.json holds 2 documents and showed two background jobs active (the nightly index script and the OKF-to-agentmemory converter). This indicates the indexing pipeline is running but only partially populated at 2 docs.

## Facts
- Tail of /home/davec/data/okf/consolidated-okf/nightly.log produced no output (log empty or missing)
- /home/davec/data/okf/indexed.json exists and contains 2 indexed documents
- Process 2579995 is running bash /home/davec/.hermes/scripts/nightly_okf_index.sh for 04:25
- Process 2581566 is running python3 /home/davec/.hermes/scripts/okf_to_agentmemory.py with --bundle /home/davec/data/okf/bundle for 04:11
- Command exited 0 with no errors; it was auto-approved by a saved 'always' approval for script execution via -e/-c flags

## Concepts
- OKF indexing pipeline
- background process monitoring
- shell diagnostic commands

## Files
- `/home/davec/data/okf/indexed.json`
- `/home/davec/data/okf/consolidated-okf/nightly.log`
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`
- `/home/davec/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 2 · Confidence: 1_
