---
type: Error
title: ChatGPT OKF sync ran but abacus conversion crashed
description: Post-tool terminal command; chatgpt_to_okf.py succeeded (406 conversations), abacus_to_okf.py raised AttributeError
resource: agentmemory://observation/obs_mtj5x14c_11f3884aea46
tags: ["OKF conversion scripts", "Python AttributeError list vs dict", "pipeline exit code masking with tail", "conversation export ingestion", "error"]
timestamp: 2026-09-01T21:11:34.375655+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 6
confidence: 1
---
# Summary

The sync pipeline converted the ChatGPT export into OKF data for all 406 conversations but failed when converting abacus data because a parsed value was a list where a dict was expected. Because output was piped through tail, the real exit status and any reindex output were masked, so the pipeline must be re-run unpiped to confirm the failure and fix the type mismatch.

## Facts
- chatgpt_to_okf.py loaded 406 conversations from /tmp/chatgpt-export/User Online Activity and reported written=406 skipped=0 with dry=False, so that conversion succeeded.
- abacus_to_okf.py crashed at line 111 in convert_file with AttributeError: 'list' object has no attribute 'get' on the line r = data.get("result") or {} — data was a list instead of a dict, called from main at line 166 via convert_file(f, OUT).
- The okf_to_agentmemory.py reindex step output was not visible because stdout was piped through tail -8.
- Reported exit_code 0 is misleading: it is the status of the last pipeline command (tail), not of the scripts; treat the run as failed until re-run without the pipe to get the real exit code.

## Concepts
- OKF conversion scripts
- Python AttributeError list vs dict
- pipeline exit code masking with tail
- conversation export ingestion

## Files
- `/Users/davec/.hermes/scripts/chatgpt_to_okf.py`
- `/Users/davec/.hermes/scripts/abacus_to_okf.py`
- `/Users/davec/.hermes/scripts/okf_to_agentmemory.py`
- `/tmp/chatgpt-export/User Online Activity`

_Importance: 6 · Confidence: 1_
