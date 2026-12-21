---
type: Error
title: abacus_to_okf.py failed: list has no .get for history
description: Post-tool call: conversion script exited with code 1 due to unexpected list from history key
resource: agentmemory://observation/obs_mtj5xrzc_5b0c2a3bba8f
tags: ["Python AttributeError list vs dict", "JSON record schema inconsistency", "data conversion pipeline Abacus to OKF", "error"]
timestamp: 2026-09-01T21:12:09.189379+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 6
confidence: 1
---
# Summary

The Abacus-to-OKF conversion script crashed while processing a file, aborting the whole batch conversion. The bug is an assumption that a record has dict-like .get() access on "history" but it was a list. Fixing the type handling should let the conversion proceed.

## Facts
- Command run: python3 ~/.hermes/scripts/abacus_to_okf.py; echo "EXIT=$?"
- Script path: /Users/davec/.hermes/scripts/abacus_to_okf.py, line 253 calls main()
- Failure at line 169 in main: out, e = convert_file(f, OUT)
- Root cause at line 115 in convert_file: hist = r.get("history") or [] raised AttributeError: 'list' object has no attribute 'get'
- Some record r returned a list instead of a dict for the "history" key access context
- Exit status reported as EXIT=1 though the shell wrapper exit_code field was 0

## Concepts
- Python AttributeError list vs dict
- JSON record schema inconsistency
- data conversion pipeline Abacus to OKF

## Files
- `/Users/davec/.hermes/scripts/abacus_to_okf.py`

_Importance: 6 · Confidence: 1_
