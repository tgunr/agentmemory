---
type: Search
title: shlex imports found across 37 files in hermes-agent
description: Searched for import.*shlex patterns in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mt34gr8b_e13e647d3a0e
tags: ["shlex imports", "Python code search", "search"]
timestamp: 2026-08-21T15:46:36.630110+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

A content search for shlex import patterns across the hermes-agent codebase returned 50 matches spanning 37+ files, indicating shlex is widely used for shell command tokenization throughout the project. The pattern appears in top-level imports, lazy inline imports, and test assertions.

## Facts
- Search found 50 matches across multiple Python files and one TypeScript file
- Files with shlex imports include methods_tools.py, lifecycle_guard.py, cli.py, gateway/run.py, gateway/status.py, code_execution_tool.py, terminal_tool.py, and various environment modules
- conftest.py imports shlex as _shlex at line 1312
- test_code_execution.py asserts the string "import json, os, shlex, tempfile, threading, time" appears in source at line 99
- remote-lifecycle.ts contains a string literal with 'import os,shlex,subprocess,sys' at line 418

## Concepts
- shlex imports
- Python code search

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
