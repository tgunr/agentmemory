---
type: CommandRun
title: Verified local model API /api/tags returns 100 models
description: Python test of localhost and 127.0.0.1:11434/api/tags
resource: agentmemory://observation/obs_muuvshn6_5e23dcc9b556
tags: ["Ollama /api/tags endpoint", "localhost IPv6 IPv4 resolution", "Python urllib request", "model listing", "commandrun"]
timestamp: 2026-10-05T06:41:02.799633+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

A Python connectivity check queried the local /api/tags endpoint through both localhost and 127.0.0.1. Both address families and both timeout settings succeeded, reporting 100 models in roughly 1.3-1.7 seconds. This confirms the local service is reachable over IPv6 and IPv4 and supports model listing.

## Facts
- Executed Python via hermes_tools terminal using /Users/davec/.hermes/hermes-agent/.venv/bin/python3; command exited 0 in 7.6s.
- localhost resolved to ::1 and 127.0.0.1 for port 11434.
- All four combinations of http://localhost:11434/api/tags and http://127.0.0.1:11434/api/tags with 2.0s and 6.0s timeouts returned OK.
- Each OK response contained models=100; measured latency was 1.33-1.68s.

## Concepts
- Ollama /api/tags endpoint
- localhost IPv6 IPv4 resolution
- Python urllib request
- model listing

_Importance: 3 · Confidence: 1_
