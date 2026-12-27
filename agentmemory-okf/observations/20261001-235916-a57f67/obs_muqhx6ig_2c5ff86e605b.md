---
type: file_write
title: Created Hermes prompt overhead analysis script
description: Python helper to measure fixed request cost from Hermes session dumps
resource: agentmemory://observation/obs_muqhx6ig_2c5ff86e605b
tags: ["Hermes request dumps", "prompt overhead analysis", "system prompt section analysis", "token estimation", "Python JSON analysis", "file_write"]
timestamp: 2026-10-02T05:01:42.325678+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

The observation records creation of a helper script for analyzing Hermes request dumps to estimate how much of each prompt is fixed overhead from system instructions and tool schemas. The script completed successfully with lint and verification passing, so it can be used to inspect interactive-session prompt costs and identify large system-prompt sections.

## Facts
- Wrote a Python script to /tmp/hermes-verify-inter.py; the tool reported 2376 bytes written, lint ok, verified true, and resolved path /private/tmp/hermes-verify-inter.py.
- The script globs ~/.hermes/sessions/request_dump_*.json and counts platform prefixes from filenames matching request_dump_([a-z]+)_.
- It excludes filenames containing _cron_ to focus on interactive desktop/TUI dumps, sorts by modification time descending, and processes up to 40 dumps.
- It reads each JSON request body and estimates token counts using len(text)/3.6 for tool schemas, messages, message roles, and system prompt sections.
- It prints per-request averages for role_system, tools, role_user, role_assistant, other roles, total, and fixed overhead as system plus schemas percentage of every request.
- It splits system prompt content into sections at newlines followed by 1-3 # headings and ranks sections by average token size, printing those above 40 average tokens.

## Concepts
- Hermes request dumps
- prompt overhead analysis
- system prompt section analysis
- token estimation
- Python JSON analysis

## Files
- `/tmp/hermes-verify-inter.py`
- `/private/tmp/hermes-verify-inter.py`

_Importance: 4 · Confidence: 1_
