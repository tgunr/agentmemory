---
type: CommandRun
title: Python script to extract EQ class from built main.js
description: Ran from /private/tmp/kilox/app/.vite/build
resource: agentmemory://observation/obs_mvauk6r8_8e19e1310abf
tags: ["Vite build output", "JavaScript class extraction", "Python regex", "commandrun"]
timestamp: 2026-10-16T10:50:54.640670+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 3
confidence: 1
---
# Summary

A Python script was executed in the Vite build directory to locate and print the EQ class definition from main.js, searching via regex and string find. The command completed successfully with exit code 0 but returned empty output, indicating the target pattern may not have been present in the file.

## Facts
- Working directory was /private/tmp/kilox/app/.vite/build
- Python script read main.js using errors="replace"
- Searched for regex pattern "class EQ" and string "var EQ = class" / "class EQ"
- Command exited with code 0 but produced no output

## Concepts
- Vite build output
- JavaScript class extraction
- Python regex

## Files
- `/private/tmp/kilox/app/.vite/build/main.js`

_Importance: 3 · Confidence: 1_
