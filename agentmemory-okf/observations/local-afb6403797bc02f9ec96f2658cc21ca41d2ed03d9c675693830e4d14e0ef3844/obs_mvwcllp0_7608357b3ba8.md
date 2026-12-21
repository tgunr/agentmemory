---
type: Search
title: Search for code health thresholds finds baselining and 2000-char limits
description: Searched /Users/davec/.hermes/hermes-agent/scripts/code_health for MAX_FILE_LINES|2000|grandfather|baseline
resource: agentmemory://observation/obs_mvwcllp0_7608357b3ba8
tags: ["code health thresholds", "baselining", "search"]
timestamp: 2026-10-31T11:59:03.440659+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 2
confidence: 1
---
# Summary

Searched the code_health directory for file line limits and baselining references. Found a FILE_LINES threshold of 2000 in config.py, baselining logic in report.py, and 2000-character error output truncation in ts_measure.py and ruff_runner.py.

## Facts
- Found 6 matches across 4 files in /Users/davec/.hermes/hermes-agent/scripts/code_health
- config.py line 26 defines "FILE_LINES": 2000 as a threshold constant
- report.py lines 90-94 references baselined units and existing pattern hits that pass
- ts_measure.py lines 55 and 88 truncate error output at 2000 characters
- ruff_runner.py line 87 truncates ruff stderr at 2000 characters

## Concepts
- code health thresholds
- baselining

## Files
- `/Users/davec/.hermes/hermes-agent/scripts/code_health/config.py`
- `/Users/davec/.hermes/hermes-agent/scripts/code_health/report.py`
- `/Users/davec/.hermes/hermes-agent/scripts/code_health/ts_measure.py`
- `/Users/davec/.hermes/hermes-agent/scripts/code_health/ruff_runner.py`

_Importance: 2 · Confidence: 1_
