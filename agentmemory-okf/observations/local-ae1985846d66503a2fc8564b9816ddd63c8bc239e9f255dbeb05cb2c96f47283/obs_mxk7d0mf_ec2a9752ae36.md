---
type: CommandRun
title: Run nightly OKF indexing script
description: Executing nightly data consolidation and indexing shell script
resource: agentmemory://observation/obs_mxk7d0mf_ec2a9752ae36
tags: ["nightly indexing", "data consolidation", "OKF index", "bash scripting", "commandrun"]
timestamp: 2026-12-12T09:18:35.367730+00:00
source: agentmemory
session_id: local-ae1985846d66503a2fc8564b9816ddd63c8bc239e9f255dbeb05cb2c96f47283
importance: 4
confidence: 1
---
# Summary

The nightly OKF indexing script was triggered via terminal to process consolidated data. The script ran successfully, reporting statistics on indexed, skipped, and converted records without errors.

## Facts
- Command executed: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh
- The script completed successfully with exit code 0
- Indexed 11 items, skipped 3824 items, total 3835 items
- Processed 433 converted items and 26 empty items
- Log file location: /Users/davec/data/consolidated-okf/nightly.log
- Output directory for bundle docs: /Users/davec/data/consolidated-okf/bundle

## Concepts
- nightly indexing
- data consolidation
- OKF index
- bash scripting

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`
- `/Users/davec/data/consolidated-okf/nightly.log`
- `/Users/davec/data/consolidated-okf/bundle`

_Importance: 4 · Confidence: 1_
