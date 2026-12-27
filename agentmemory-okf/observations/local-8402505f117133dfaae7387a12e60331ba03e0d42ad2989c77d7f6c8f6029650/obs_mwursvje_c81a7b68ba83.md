---
type: CommandRun
title: Agentmemory log check reveals summarization failures
description: Inspected /tmp/agentmemory.stderr.log for kilo-related errors
resource: agentmemory://observation/obs_mwursvje_c81a7b68ba83
tags: ["agentmemory summarization", "circuit_breaker_open", "OpenAI API 404 model_not_found", "kilo gateway model routing", "log inspection", "commandrun"]
timestamp: 2026-11-24T14:08:47.018335+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 6
confidence: 1
---
# Summary

A terminal log check of /tmp/agentmemory.stderr.log revealed repeated agentmemory summarization failures caused by an open circuit breaker, plus two 404 model_not_found errors for the unavailable gateway model kilo/kilo-auto/balanced. This points to a misconfigured or unreachable summarization backend/model, which can prevent memory summaries from completing.

## Facts
- The terminal tool reported status ok and error_message null.
- Command: tail -n 20 /tmp/agentmemory.stderr.log 2>/dev/null | grep -iE "kilo|compress|retry|LLM|error|failed" | head -20 with timeout 10.
- Output showed repeated [agentmemory] error Summarize failed entries with error circuit_breaker_open for multiple session IDs, at least 15 entries spanning evt_00fcf70bc0017GPaT45DkjAZ0q through evt_00fd83116001bh6Mf4D2GWq9jg.
- Two later entries, evt_00fd9c26d00189Q1wegT56gb1d and evt_00fd97823001iTyd7GnNUq2y4r, failed with OpenAI API error 404 model_not_found: the requested model 'kilo/kilo-auto/balanced' does not exist; the error advises using an exact model id from /api/gateway/models.
- The log output included a partially visible [OTel] WebSocket-related line before truncation.

## Concepts
- agentmemory summarization
- circuit_breaker_open
- OpenAI API 404 model_not_found
- kilo gateway model routing
- log inspection

## Files
- `/tmp/agentmemory.stderr.log`

_Importance: 6 · Confidence: 1_
