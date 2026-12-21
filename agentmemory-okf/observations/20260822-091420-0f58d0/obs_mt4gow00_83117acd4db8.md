---
type: CommandRun
title: Hermes config probe failed on three localhost ports
description: curl | python3 JSON parsing returned empty responses on ports 63317, 63630, 57206
resource: agentmemory://observation/obs_mt4gow00_83117acd4db8
tags: ["Hermes config API", "localhost port probing", "JSON parsing", "pipe to interpreter security risk", "Python JSONDecodeError", "commandrun"]
timestamp: 2026-08-22T14:16:37.628701+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

Attempted to fetch Hermes configuration from three local ports and parse the JSON with Python to extract profile and quick_commands keys. All endpoints returned empty bodies, so json.load() raised JSONDecodeError on each. The command was also flagged by a security scan for piping curl directly into the Python interpreter.

## Facts
- Working directory: /Users/davec/.hermes
- Queried http://127.0.0.1:63317/hermes/config, http://127.0.0.1:63630/hermes/config, and http://127.0.0.1:57206/hermes/config
- All three responses were empty or non-JSON, causing json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
- Python version: 3.13.2 via pyenv at /Users/davec/.pyenv/versions/3.13.2
- Exit code: 1
- Security scan flagged command as HIGH risk: pipe curl output directly to python3 interpreter

## Concepts
- Hermes config API
- localhost port probing
- JSON parsing
- pipe to interpreter security risk
- Python JSONDecodeError

## Files
- `/Users/davec/.hermes`

_Importance: 5 · Confidence: 1_
