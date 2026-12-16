---
type: CommandRun
title: Attempt to fetch Hermes config and status
description: Querying local Hermes service via curl and python
resource: agentmemory://observation/obs_mt4cldhn_d5debea6025d
tags: ["JSON decoding error", "local service discovery", "REST API debugging", "commandrun"]
timestamp: 2026-08-22T12:21:55.203767+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 3
confidence: 1
---
# Summary

The agent attempted to retrieve configuration and status from the local Hermes service at port 60999. The commands failed because the JSON decoder could not parse the response, indicating the service either returned an empty body or an invalid format.

## Facts
- Command attempted to curl http://127.0.0.1:60999/hermes/config and /hermes/status
- Both attempts failed with json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
- The error suggests the endpoints returned empty responses or non-JSON content
- The command was flagged by security scan for piping curl to python3

## Concepts
- JSON decoding error
- local service discovery
- REST API debugging

_Importance: 3 · Confidence: 1_
