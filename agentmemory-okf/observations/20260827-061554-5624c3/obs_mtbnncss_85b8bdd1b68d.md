---
type: FileRead
title: Read USAA refresh pipeline script
description: refresh.py orchestrates process, analyze, and AI categorization scripts
resource: agentmemory://observation/obs_mtbnncss_85b8bdd1b68d
tags: ["Python subprocess orchestration", "banking CSV pipeline", "fileread"]
timestamp: 2026-08-27T15:05:46.634365+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 2
confidence: 1
---
# Summary

refresh.py is a small orchestration entry point for the USAA banking analysis pipeline. It executes three analysis scripts via python3, printing output or stderr for each.

## Facts
- Script runs analysis/process.py, analysis/analyze.py, and analysis/ai_categorize.py in sequence
- Uses subprocess.run with captured stdout/stderr and reports errors without stopping the pipeline
- BASE resolves to the script's parent directory and ANALYSIS is BASE/analysis

## Concepts
- Python subprocess orchestration
- banking CSV pipeline

## Files
- `/Users/davec/Documents/Finance/USAA/refresh.py`

_Importance: 2 · Confidence: 1_
