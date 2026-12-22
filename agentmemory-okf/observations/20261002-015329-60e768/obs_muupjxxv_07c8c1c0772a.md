---
type: file_edit
title: Add stdlib_names() function and STDLIB constant to qc-seven.py
description: Patch inserted stdlib module detection before analyze(sp) function
resource: agentmemory://observation/obs_muupjxxv_07c8c1c0772a
tags: ["stdlib module detection", "Python interpreter compatibility", "sys.stdlib_module_names", "fallback constant", "file_edit"]
timestamp: 2026-10-05T03:46:26.319267+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

A patch inserted a new stdlib_names() function and STDLIB constant into /private/tmp/qc-seven.py, placed immediately before the existing analyze(sp) function. The function dynamically collects standard library module names from available Python interpreters (preferring >=3.10 which exposes sys.stdlib_module_names), with a hardcoded fallback set for older interpreters. The edit succeeded with clean lint output.

## Facts
- Modified file: /private/tmp/qc-seven.py
- Added stdlib_names() function that queries Python interpreters >=3.10 for sys.stdlib_module_names
- Function iterates over interps.values() plus sys.executable, falls back to hardcoded set if all fail
- Hardcoded fallback includes os, sys, re, json, subprocess, ast, shutil, glob, typing, pathlib, collections, itertools, hashlib, tempfile, dataclasses, textwrap, argparse, stat
- Added module-level STDLIB = stdlib_names() constant
- Comment notes orchestrator may run under /usr/bin/python3 (3.9.6) which lacks sys.stdlib_module_names
- Patch applied successfully, lint status: ok

## Concepts
- stdlib module detection
- Python interpreter compatibility
- sys.stdlib_module_names
- fallback constant

## Files
- `/private/tmp/qc-seven.py`

_Importance: 5 · Confidence: 1_
