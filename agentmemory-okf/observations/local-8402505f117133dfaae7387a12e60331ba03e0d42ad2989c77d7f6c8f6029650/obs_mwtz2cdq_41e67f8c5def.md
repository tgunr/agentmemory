---
type: CommandRun
title: Debug scan failure results
description: Running scan_failed.py to inspect compression errors
resource: agentmemory://observation/obs_mwtz2cdq_41e67f8c5def
tags: ["data compression failure", "observation processing", "compression_failed", "commandrun"]
timestamp: 2026-11-24T00:44:19.886491+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 6
confidence: 1
---
# Summary

The agent executed a diagnostic script to inspect failed observation processing. The output reveals a recurring "compression_failed" error across multiple observation IDs, suggesting an issue with the data compression pipeline.

## Facts
- Multiple observations (obs_mwty...) failed with error: compression_failed
- Failure attempts range from 3 to 5 for failed observations
- Several pending observations exist with 1 attempt each

## Concepts
- data compression failure
- observation processing
- compression_failed

## Files
- `/tmp/scan_failed.py`

_Importance: 6 · Confidence: 1_
