---
type: CommandRun
title: Ollama server logs show slow/failed API requests with active connections
description: Inspected GIN log entries and TCP connections on port 11434
resource: agentmemory://observation/obs_mwa6op99_5c66c81236fb
tags: ["Ollama API server", "GIN web framework logging", "HTTP status codes 499 and 500", "TCP connection inspection", "llm inference endpoint monitoring", "commandrun"]
timestamp: 2026-11-10T04:22:16.786816+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to grep recent GIN log entries from the Ollama server log and list established TCP connections on port 11434. The logs reveal several slow or failed requests including a 500 on /api/tags and 499 client-disconnected responses on chat completions, each taking 2-3 minutes. Multiple active connections indicate ongoing traffic between local node clients and ollama server instances across localhost and LAN addresses.

## Facts
- Log file: ~/.ollama/logs-local/server.log
- Two GET /api/version requests returned 200 in ~43-49µs from 127.0.0.1
- GET /api/tags returned 500 after 2m0s from 127.0.0.1
- Two POST /v1/chat/completions requests returned 499 after 2m0s and 3m0s from 127.0.0.1
- HEAD / from 192.168.88.7 returned 200 in 21.416µs
- Active ESTABLISHED TCP connections on port 11434 involve node and ollama processes on 127.0.0.1, 10.1.2.7, and 192.168.88.7
- Command exit code: 0

## Concepts
- Ollama API server
- GIN web framework logging
- HTTP status codes 499 and 500
- TCP connection inspection
- llm inference endpoint monitoring

## Files
- `~/.ollama/logs-local/server.log`

_Importance: 5 · Confidence: 1_
