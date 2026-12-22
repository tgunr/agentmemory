---
type: CommandRun
title: himalaya envelope list JSON parsing failed
description: Python script crashed parsing himalaya email output
resource: agentmemory://observation/obs_mxvtr5x3_7646b65e25bf
tags: ["himalaya email CLI", "JSON parsing", "Python AttributeError", "commandrun"]
timestamp: 2026-12-20T12:30:54.901959+00:00
source: agentmemory
session_id: local-e7479501b4bfed684bcb06454bb1a37daeb0416beaf186a6b204c762ab41208d
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes from two himalaya accounts and parse them with Python. The parser crashed because the JSON elements were strings instead of dictionaries, preventing attribute access. This indicates a mismatch between expected and actual himalaya JSON output structure.

## Facts
- Command ran himalaya envelope list for accounts "default" and "gmail" with --page-size 300 --json
- Output redirected to /tmp/def.json and /tmp/gm.json
- Python parser failed with AttributeError: 'str' object has no attribute 'get'
- Error occurred on account "default" which had 1 message, at line accessing m.get('subject')
- Exit code was 1, indicating command failure
- The message object m was a string rather than a dict, suggesting unexpected JSON structure from himalaya

## Concepts
- himalaya email CLI
- JSON parsing
- Python AttributeError

## Files
- `/tmp/def.json`
- `/tmp/gm.json`

_Importance: 4 · Confidence: 1_
