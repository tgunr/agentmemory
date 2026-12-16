---
type: file_edit
title: Update nightly indexing script with external adapters
description: Modifying nightly_okf_index.sh to include platform adapters
resource: agentmemory://observation/obs_mtj5u9gv_c664ce00e7ca
tags: ["bash scripting", "idempotent workflows", "data pipeline", "OKF conversion", "file_edit"]
timestamp: 2026-09-01T21:09:25.225162+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 5
confidence: 1
---
# Summary

The nightly indexing script was updated to include the processing of external platform data. This allows ChatGPT and Abacus exports to be converted to OKF format automatically during the nightly rebuild process.

## Facts
- Added step 1b to the nightly indexing workflow
- Added idempotent checks for ChatGPT and Abacus export directories in /tmp
- The script now triggers chatgpt_to_okf.py and abacus_to_okf.py if source data exists

## Concepts
- bash scripting
- idempotent workflows
- data pipeline
- OKF conversion

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
