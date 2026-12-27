---
type: CommandRun
title: Inspect abacus_to_okf.py script and export file count
description: Verify script exists and count source JSON files
resource: agentmemory://observation/obs_mti8jwj2_df87a0c6e20f
tags: ["Abacus.ai export conversion", "OKF v0.1", "deployment conversation export", "commandrun"]
timestamp: 2026-09-01T05:37:34.572249+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 2
confidence: 1
---
# Summary

Ran a quick inspection of the conversion script and its input directory. The script is a small 285-byte Python converter targeting OKF v0.1, and there are 448 source conversation JSON files to process. No errors occurred.

## Facts
- Script path: /Users/davec/.hermes/scripts/abacus_to_okf.py (285 bytes)
- Script converts Abacus.ai deployment conversation exports to OKF v0.1 format
- Input directory: /tmp/abacus-export/full/*.json (one file per getDeploymentConversation response)
- 448 JSON files present in /tmp/abacus-export/full/

## Concepts
- Abacus.ai export conversion
- OKF v0.1
- deployment conversation export

## Files
- `/Users/davec/.hermes/scripts/abacus_to_okf.py`

_Importance: 2 · Confidence: 1_
