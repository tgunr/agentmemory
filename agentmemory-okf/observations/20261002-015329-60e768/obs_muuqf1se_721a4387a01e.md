---
type: CommandRun
title: qc-check.py fails with NameError for undefined 'cpy'
description: Ran /usr/bin/python3 /tmp/qc-check.py; exit code 1
resource: agentmemory://observation/obs_muuqf1se_721a4387a01e
tags: ["Python NameError", "undefined variable", "QC script", "commandrun"]
timestamp: 2026-10-05T04:10:37.642644+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

A quality-check Python script at /tmp/qc-check.py crashed at line 24 because it referenced an undefined variable 'cpy' while formatting a string comparing len(live) and live == copy. The name 'cpy' is likely a typo for 'copy'. The command returned exit code 1, signaling QC failure.

## Facts
- Command: /usr/bin/python3 /tmp/qc-check.py; echo "CHECK rc=$?"
- Error: NameError: name 'cpy' is not defined at /tmp/qc-check.py line 24
- Faulty line: % (len(live), len(cpy), live == copy)) — references 'cpy' while comparing 'live == copy'
- Python exit code: 1; shell CHECK rc=1

## Concepts
- Python NameError
- undefined variable
- QC script

## Files
- `/tmp/qc-check.py`

_Importance: 5 · Confidence: 1_
