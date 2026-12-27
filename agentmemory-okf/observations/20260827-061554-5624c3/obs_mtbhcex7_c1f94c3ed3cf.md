---
type: CommandRun
title: Python CSV DictWriter fails with fieldnames mismatch
description: SSH remote execution of paypal_crossref.py
resource: agentmemory://observation/obs_mtbhcex7_c1f94c3ed3cf
tags: ["Python csv.DictWriter fieldnames mismatch", "SSH remote script execution", "PayPal cross-reference analysis", "commandrun"]
timestamp: 2026-08-27T12:09:18.459112+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

A remote Python script failed during CSV writing because dictionary rows contained keys 'fees' and 'total' that were not declared in the CSV writer's fieldnames. The error occurred in csv.DictWriter._dict_to_list while writing cross_rows. The script is part of a USAA finance analysis workflow and was executed over SSH on pro.local.

## Facts
- Command: ssh pro.local 'python3 ~/Documents/Finance/USAA/analysis/paypal_crossref.py 2>&1'
- Script path: /Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py
- Error at line 192: writer.writerows(cross_rows)
- Error at line 270: main() invocation
- Exception: ValueError dict contains fields not in fieldnames: 'fees', 'total'
- Python version: 3.9 (Xcode framework)
- Exit code: 0 (error captured in stdout/stderr)

## Concepts
- Python csv.DictWriter fieldnames mismatch
- SSH remote script execution
- PayPal cross-reference analysis

## Files
- `/Users/davec/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 5 · Confidence: 1_
