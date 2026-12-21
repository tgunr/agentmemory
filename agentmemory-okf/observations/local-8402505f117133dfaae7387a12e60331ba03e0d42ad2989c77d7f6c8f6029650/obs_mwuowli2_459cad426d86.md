---
type: file_write
title: Compression recovery script for all sessions
description: Python script writes retry-based recovery across agent memory sessions
resource: agentmemory://observation/obs_mwuowli2_459cad426d86
tags: ["memory compression recovery", "Kilo balanced model", "API cursor pagination", "Bearer token authentication", "retry logic", "file_write"]
timestamp: 2026-11-24T12:47:41.786906+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

A Python script was written to perform full compression recovery across all agent memory sessions using the Kilo balanced model. It paginates through sessions, retries recovery per session across multiple rounds, and logs each recovered or failed observation. The operation completed successfully in 1055ms.

## Facts
- Script targets http://127.0.0.1:3111/agentmemory/compression/retry for compression recovery
- Lists sessions via http://127.0.0.1:3111/agentmemory/sessions with cursor pagination (limit=500)
- Uses Bearer token Authorization header (SECRET, redacted in output)
- Recovers each session with up to max_rounds=3 retry rounds and limit=100 per page
- Tracks recovered, failed, and attempted counts; logs RECOVERED observationIds
- Tool call completed in 1055ms with status ok and no error

## Concepts
- memory compression recovery
- Kilo balanced model
- API cursor pagination
- Bearer token authentication
- retry logic

_Importance: 5 · Confidence: 1_
