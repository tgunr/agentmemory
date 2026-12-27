---
type: CommandRun
title: Probe Ollama endpoints on localhost and mini.local
description: HTTP probes failed while TCP port on mini.local was open
resource: agentmemory://observation/obs_mwa49rpa_20dd790b5dc4
tags: ["Ollama", "endpoint probe", "network diagnostics", "commandrun"]
timestamp: 2026-11-10T03:14:40.889604+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 4
confidence: 1
---
# Summary

Curl requests to both Ollama API endpoints returned 000, indicating no successful HTTP response within the 5-second timeout. However, the TCP connection to mini.local:11434 succeeded, so the host and port are reachable but the Ollama HTTP service may not be responding or may require different access.

## Facts
- curl to http://127.0.0.1:11434/api/tags returned HTTP code 000
- curl to http://mini.local:11434/api/tags returned HTTP code 000
- nc -z -G 3 mini.local 11434 succeeded and reported port open
- Command exit code was 0

## Concepts
- Ollama
- endpoint probe
- network diagnostics

_Importance: 4 · Confidence: 1_
