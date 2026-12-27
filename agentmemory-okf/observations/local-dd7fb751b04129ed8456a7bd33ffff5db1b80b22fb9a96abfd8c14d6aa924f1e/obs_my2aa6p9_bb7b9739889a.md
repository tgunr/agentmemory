---
type: CommandRun
title: himalaya envelope list command failed with JSON decode error
description: terminal command run via cron task
resource: agentmemory://observation/obs_my2aa6p9_bb7b9739889a
tags: ["CLI email client", "JSON parsing", "pipe", "himalaya", "cron", "commandrun"]
timestamp: 2026-12-25T01:00:13.293645+00:00
source: agentmemory
session_id: local-dd7fb751b04129ed8456a7bd33ffff5db1b80b22fb9a96abfd8c14d6aa924f1e
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using himalaya and pipe the JSON output to a Python parser, but failed because himalaya produced empty or invalid output, causing json.load() to raise JSONDecodeError on empty stdin. The command exited with code 1 after 295ms, indicating no email data was returned for parsing.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 40 --output json piped to python3 JSON parser
- Error: json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
- Exit code: 1, is_error: true, duration: 295 ms
- Task ID: cron:4146a8cc1cca:7c293c8a65fe4c389aaca2fcf63c5339
- Python interpreter: /Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/lib/python3.14/

## Concepts
- CLI email client
- JSON parsing
- pipe
- himalaya
- cron

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
