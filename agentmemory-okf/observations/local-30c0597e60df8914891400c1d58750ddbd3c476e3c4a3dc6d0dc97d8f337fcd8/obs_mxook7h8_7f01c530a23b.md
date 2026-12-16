---
type: CommandRun
title: Run QA metrics and inspect rescue/faint rows
description: Executing qa.py and analyzing final_metrics.json
resource: agentmemory://observation/obs_mxook7h8_7f01c530a23b
tags: ["QA metrics", "data validation", "statistical summary", "commandrun"]
timestamp: 2026-12-15T12:31:09.020570+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 4
confidence: 1
---
# Summary

The user executed a QA script to evaluate model performance metrics across different classes. The results highlight specific edge cases involving high corner values and low ink levels, specifically identifying which rows were flagged for rescue/faint processing.

## Facts
- Command output shows summary statistics for classes C, D, and L (n=21, 71, 4 respectively).
- Identified 8 rows with corner > 60 (mostly classes A and C).
- Identified 1 row with faint ink50 < 25 (class A).
- Rescue/faint rows identified: [(62, 3.5, 'A'), (63, 3.5, 'A'), (64, 2.78, 'A'), (65, 2.78, 'A'), (69, 2.63, 'A'), (174, 2.04, 'D')].
- Counter shows 6 rows (5 of class A, 1 of class D) have gain != 1.0.

## Concepts
- QA metrics
- data validation
- statistical summary

## Files
- `final_metrics.json`
- `qa.py`

_Importance: 4 · Confidence: 1_
