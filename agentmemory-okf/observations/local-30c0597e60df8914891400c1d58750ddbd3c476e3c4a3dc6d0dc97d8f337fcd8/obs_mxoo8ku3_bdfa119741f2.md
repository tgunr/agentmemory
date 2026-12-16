---
type: Error
title: Python QA script crash
description: Execution of qa.py failed with TypeError
resource: agentmemory://observation/obs_mxoo8ku3_bdfa119741f2
tags: ["TypeError", "lambda function error", "Python debugging", "error"]
timestamp: 2026-12-15T12:22:06.459106+00:00
source: agentmemory
session_id: local-30c0597e60df8914891400c1d58750ddbd3c476e3c4a3dc6d0dc97d8f337fcd8
importance: 5
confidence: 1
---
# Summary

Running the QA script resulted in a crash during the gold standard rendering process. The error is a type mismatch where an integer is being subtracted from a tuple in a lambda function within goldmap.py.

## Facts
- Command: cd /Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work && time python3 qa.py
- Error: TypeError: unsupported operand type(s) for -: 'int' and 'tuple'
- Error location: goldmap.py, line 82, in ink_table
- Specific line: g = min(cands, key=lambda c: abs(v - c))

## Concepts
- TypeError
- lambda function error
- Python debugging

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/qa.py`
- `/Users/davec/.hermes/kanban/workspaces/t_5d16d3de/work/goldmap.py`

_Importance: 5 · Confidence: 1_
