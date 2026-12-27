---
type: CommandRun
title: llama-server resource usage and agentmemory stderr errors
description: Terminal inspection of llama-server process and agentmemory log
resource: agentmemory://observation/obs_mwuqx579_eac6d3d0a795
tags: ["resource monitoring", "OpenAI API error", "model_not_found", "agentmemory", "llama-server", "WebSocket error", "search index flush", "commandrun"]
timestamp: 2026-11-24T13:44:06.549307+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

A terminal command checked llama-server resource usage and tailed agentmemory's stderr log. The process showed 27% CPU and 38.3% memory usage. The log revealed repeated OpenAI API 404 errors because model 'kilo/kilo-auto/balanced' does not exist, OTel WebSocket errors, and a search index flush timeout indicating the engine is probably gone.

## Facts
- llama-server process consuming 27.0% CPU and 38.3% memory
- agentmemory summarization failed twice with OpenAI API 404 for model 'kilo/kilo-auto/balanced'
- Error type is model_not_found; exact model id required from /api/gateway/models
- [OTel] WebSocket error logged
- Search index flush timed out after 4000ms; engine likely unavailable

## Concepts
- resource monitoring
- OpenAI API error
- model_not_found
- agentmemory
- llama-server
- WebSocket error
- search index flush

## Files
- `/tmp/agentmemory.stderr.log`

_Importance: 4 · Confidence: 1_
