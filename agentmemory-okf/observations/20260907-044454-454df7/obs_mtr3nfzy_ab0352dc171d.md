---
type: CommandRun
title: API returns "Not found" for artist top songs endpoint
description: curl to localhost:8443/api/artist/1888289914/top-songs returned error payload
resource: agentmemory://observation/obs_mtr3nfzy_ab0352dc171d
tags: ["REST API error handling", "JSON response parsing", "artist top songs endpoint", "commandrun"]
timestamp: 2026-09-07T10:30:17.275128+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 4
confidence: 1
---
# Summary

A curl request to the local API endpoint for artist 1888289914's top songs returned a "Not found" error instead of song data. The response contained only an "error" key with no "data" array, indicating the artist or endpoint is unavailable. The shell command completed successfully (exit code 0) but the API itself returned an error payload.

## Facts
- Requested GET http://localhost:8443/api/artist/1888289914/top-songs via curl, output saved to /tmp/ts.json
- Response body was {"error": "Not found"} with no "data" key present
- Python JSON parsing confirmed keys: ['error'], data length: 0
- Shell command exit code was 0 with no shell-level error

## Concepts
- REST API error handling
- JSON response parsing
- artist top songs endpoint

## Files
- `/tmp/ts.json`

_Importance: 4 · Confidence: 1_
