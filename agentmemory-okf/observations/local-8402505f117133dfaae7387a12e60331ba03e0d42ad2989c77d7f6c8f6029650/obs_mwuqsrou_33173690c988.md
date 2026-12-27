---
type: CommandRun
title: Ollama model API endpoint timed out on localhost
description: curl GET http://127.0.0.1:11434/v1/models exceeded max-time
resource: agentmemory://observation/obs_mwuqsrou_33173690c988
tags: ["Ollama API", "localhost HTTP timeout", "curl connectivity diagnosis", "model server endpoint", "commandrun"]
timestamp: 2026-11-24T13:40:42.414487+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

A connectivity probe to a local Ollama-compatible model API at port 11434 established a TCP connection but hung on the GET /v1/models request, exceeding the 10-second max-time limit. The curl process reported operation timed out after 10069 milliseconds with zero bytes transferred, indicating the local model server accepted the connection but did not respond.

## Facts
- curl connected to 127.0.0.1:11434 but received 0 bytes before timing out after 10069 ms
- curl --max-time 10 reported error (28) Operation timed out while the wrapper logged exit_code 0
- Total command duration was 11152 ms with no wrapper-level error reported
- HTTP GET /v1/models request headers were sent but no response body or headers came back

## Concepts
- Ollama API
- localhost HTTP timeout
- curl connectivity diagnosis
- model server endpoint

_Importance: 4 · Confidence: 1_
