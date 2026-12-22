---
type: FileRead
title: Read jev_arm.py compaction eval file (lines 400-469)
description: /Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py
resource: agentmemory://observation/obs_mv2irrz8_85c6ef7f9e9c
tags: ["context compression", "OpenRouter Decisions API", "JevCompactor", "tool call dropping", "fileread"]
timestamp: 2026-10-10T14:58:43.937173+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 6
confidence: 1
---
# Summary

Read portion of jev_arm.py revealing the JevCompactor class and openrouter_asker helper used for LLM-driven context compaction in an eval arm. The code filters messages based on drop actions and queries OpenRouter's Decisions API to decide which tool calls to keep or drop. This is core compaction logic for the Hermes agent eval framework.

## Facts
- File is 561 lines total, 21854 bytes; read showed lines 400-469, truncated
- Lines 400-421 end a message-filtering function handling drop_result and drop_call actions
- openrouter_asker() returns a callable over OpenRouter's Decisions API using urllib.request
- API key sourced from OPENROUTER_API_KEY env var; model from OPENROUTER_JEV_MODEL; URL from OPENROUTER_DECISIONS_URL
- JevCompactor class implements ContextCompressor.compress() call shape with asker, options, concurrency (default 4)
- JevCompactor tracks usage, stats, decisions, and last summary error
- _ask_batch method sends a batch of ToolCall objects to the asker and expects a dict of answers

## Concepts
- context compression
- OpenRouter Decisions API
- JevCompactor
- tool call dropping

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`

_Importance: 6 · Confidence: 1_
