---
type: CommandRun
title: Terminal Command Execution
description: Checking agent statuses and tags
resource: agentmemory://observation/obs_mwtauedu_d0cf10d0f3c5
tags: ["curl", "HTTP status codes", "commandrun"]
timestamp: 2026-11-23T13:26:18.446942+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 6
confidence: 0.9
---
# Summary

The command successfully retrieved HTTP status codes (200) for two endpoints and fetched tagged data, confirming agent health. The output includes a JSON response with model details.

## Facts
- Executed command: curl -s -o /dev/null -w "livez:%{http_code}\nhealth:%{http_code}\n" http://127.0.0.1:3111/agentmemory/livez; curl -s http://127.0.0.1:11434/api/tags 2>/dev/null
- Response: livez:200\nhealth:200\n---ollama tags---

## Concepts
- curl
- HTTP status codes

## Files
- `http://127.0.0.1:3111/agentmemory/livez`
- `http://127.0.0.1:11434/api/tags`

_Importance: 6 · Confidence: 0.9_
