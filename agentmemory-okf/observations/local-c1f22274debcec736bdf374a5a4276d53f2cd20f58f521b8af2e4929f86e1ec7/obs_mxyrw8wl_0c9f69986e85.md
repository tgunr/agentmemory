---
type: CommandRun
title: Weather.gov API forecast fetch fails with KeyError: 'updated'
description: curl pipeline to api.weather.gov gridpoints HGX/59,124
resource: agentmemory://observation/obs_mxyrw8wl_0c9f69986e85
tags: ["weather API", "JSON parsing", "KeyError", "curl", "cron job", "commandrun"]
timestamp: 2026-12-22T14:02:11.349553+00:00
source: agentmemory
session_id: local-c1f22274debcec736bdf374a5a4276d53f2cd20f58f521b8af2e4929f86e1ec7
importance: 5
confidence: 1
---
# Summary

A shell command fetched the National Weather Service gridpoint forecast for HGX/59,124 and attempted to parse the JSON response with Python. The script failed because the "properties" object lacked an "updated" key, raising KeyError and causing the command to exit with code 1 after 2253 ms.

## Facts
- Command: curl -fsSL --max-time 10 'https://api.weather.gov/gridpoints/HGX/59,124/forecast' piped to python3 JSON parser
- Tool: terminal, exit code 1, status error, duration 2253 ms
- Python error: KeyError: 'updated' at properties level of parsed JSON response
- Task ID: cron:a9b330e497a5:4ae629df52b5422490ae4cb89ddef314

## Concepts
- weather API
- JSON parsing
- KeyError
- curl
- cron job

_Importance: 5 · Confidence: 1_
