---
type: Error
title: Python script KeyError on quality dict lookup
description: post_tool_call hook executing code to analyze bench7_results.json
resource: agentmemory://observation/obs_mt4htoye_cbd846345381
tags: ["dictionary key mismatch", "KeyError exception", "benchmark result aggregation", "error"]
timestamp: 2026-08-22T14:48:21.395481+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 4
confidence: 1
---
# Summary

A Python analysis script crashed with a KeyError because it tried to look up quality verdicts using full problem-id strings ('P1 conceptual', etc.) while the quality dictionary is keyed by short labels ('P1', 'P2', 'P3'). The mismatch prevented any model quality scores from being computed or printed.

## Facts
- Script attempted to index quality[m][p] where pids=['P1 conceptual','P2 how-to (scoped)','P3 domain']
- quality dict keys are short forms: 'P1', 'P2', 'P3', causing KeyError: 'P1 conceptual'
- Error occurred at line 29 in the score calculation: qs=round(sum(score_map[quality[m][p]] for p in pids)/3,2)
- The script loaded /tmp/bench7_results.json and defined quality verdicts manually for 7 models across 3 problem types
- Exit code 1, duration 0.06s, no stdout table rows printed due to early crash

## Concepts
- dictionary key mismatch
- KeyError exception
- benchmark result aggregation

## Files
- `/tmp/bench7_results.json`
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes_sandbox_5czo45t0/script.py`

_Importance: 4 · Confidence: 1_
