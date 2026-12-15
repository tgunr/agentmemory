---
type: FileRead
title: Read compression recovery documentation
description: /agentmemory/compression/retry guide
resource: agentmemory://observation/obs_mwuthihc_aa58ae69f58c
tags: ["observation compression", "AgentMemory API", "error recovery", "state store scanning", "fileread"]
timestamp: 2026-11-24T14:55:56.112911+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

The agent read the documentation for the compression recovery procedure in AgentMemory. This file provides the necessary API endpoints and a Python script for scanning the raw state store to distinguish between recoverable failures and unrecoverable empty observations.

## Facts
- The endpoint `POST /agentmemory/compression/retry` recovers observations that failed compression due to model swaps, timeouts, or outages.
- Requires AgentMemory v0.9.32+.
- Empty observations (missing toolOutput, toolInput, userPrompt, or assistantResponse) are permanently unrecoverable.
- Failure modes include `parse_failed`, `compression_failed`, and `source_unavailable`.
- Recovery involves listing sessions via `GET /agentmemory/viewer/sessions` and then POSTing to the retry endpoint with pagination via `nextCursor`.

## Concepts
- observation compression
- AgentMemory API
- error recovery
- state store scanning

## Files
- `/Users/davec/.hermes/skills/agent-memory-infrastructure/references/compression-recovery.md`

_Importance: 5 · Confidence: 1_
