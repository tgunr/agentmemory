---
type: CommandRun
title: Ollama API tags endpoint connection timed out on localhost:11434
description: curl request to http://127.0.0.1:11434/api/tags exceeded 10 second max-time
resource: agentmemory://observation/obs_mwupuv8k_dcabc0f59843
tags: ["Ollama", "HTTP API", "connection timeout", "localhost", "commandrun"]
timestamp: 2026-11-24T13:14:20.708256+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

A diagnostic curl request to the Ollama REST API tags endpoint on localhost port 11434 timed out after approximately 10 seconds. The TCP connection succeeded but the server did not respond within the --max-time limit, returning curl error 28. This indicates the Ollama service may not be running or is not responding to HTTP requests on that port.

## Facts
- Command: curl -v --max-time 10 http://127.0.0.1:11434/api/tags 2>&1 | tail -20
- TCP connection to 127.0.0.1:11434 succeeded but no bytes received; operation timed out after 10002 ms
- curl error 28 Operation timed out, 0 bytes received
- Tool duration 33589 ms, status ok, no error_message

## Concepts
- Ollama
- HTTP API
- connection timeout
- localhost

_Importance: 4 · Confidence: 1_
