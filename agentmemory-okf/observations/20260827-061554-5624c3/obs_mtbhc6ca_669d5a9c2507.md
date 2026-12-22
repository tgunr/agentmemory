---
type: CommandRun
title: SSH execution of paypal_crossref.py failed with exit code 255
description: Remote Python script run on pro.local via terminal
resource: agentmemory://observation/obs_mtbhc6ca_669d5a9c2507
tags: ["SSH remote execution", "Python script execution", "exit code 255", "commandrun"]
timestamp: 2026-08-27T12:09:07.331836+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to run a Python cross-reference script remotely over SSH on host pro.local. The execution failed with exit code 255, returning no output and no error, suggesting a connection or remote runtime failure rather than a script logic error.

## Facts
- Command: ssh pro.local 'python3 ~/Documents/Finance/USAA/analysis/paypal_crossref.py'
- Exit code: 255
- Stdout output: empty
- Error message: null
- Remote script path: ~/Documents/Finance/USAA/analysis/paypal_crossref.py

## Concepts
- SSH remote execution
- Python script execution
- exit code 255

## Files
- `~/Documents/Finance/USAA/analysis/paypal_crossref.py`

_Importance: 5 · Confidence: 1_
