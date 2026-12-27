---
type: CommandRun
title: OKF bundle processing indexed 491 docs
description: Terminal executed okf_to_agentmemory.py with chunked processing
resource: agentmemory://observation/obs_mxu9d41s_e0943e3e06c8
tags: ["document indexing", "batch processing", "agent memory", "OKF bundle", "commandrun"]
timestamp: 2026-12-19T10:12:20.800243+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A terminal command executed the okf_to_agentmemory.py script to process an OKF data bundle in chunks of 2 with 2-second pauses. The command completed successfully after approximately 2 minutes, and verification confirmed 491 documents were indexed into /home/davec/data/okf/indexed.json.

## Facts
- Ran python3 ~/.hermes/scripts/okf_to_agentmemory.py --bundle ~/data/okf/bundle --chunk 2 --chunk-pause 2
- Command completed in 120362ms with exit code 0
- 8 chunks of 2 processed with 2-second pauses between chunks
- 491 indexed documents in /home/davec/data/okf/indexed.json
- Task ID: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43

## Concepts
- document indexing
- batch processing
- agent memory
- OKF bundle

## Files
- `/home/davec/.hermes/scripts/okf_to_agentmemory.py`
- `/home/davec/data/okf/bundle`
- `/home/davec/data/okf/indexed.json`

_Importance: 5 · Confidence: 1_
