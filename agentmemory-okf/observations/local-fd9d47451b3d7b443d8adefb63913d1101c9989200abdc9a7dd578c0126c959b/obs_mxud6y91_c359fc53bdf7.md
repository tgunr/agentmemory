---
type: CommandRun
title: Grep for LLM timeout config in agentmemory providers
description: Ran in /opt/mcp/agentmemory searching _fetch.ts and openai.ts
resource: agentmemory://observation/obs_mxud6y91_c359fc53bdf7
tags: ["LLM timeout configuration", "environment variable precedence", "agentmemory providers", "commandrun"]
timestamp: 2026-12-19T11:59:31.813216+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

Searched agentmemory provider sources to understand LLM timeout configuration. Found that AGENTMEMORY_LLM_TIMEOUT_MS is read in _fetch.ts with a 60000ms default and hard-capped by HARD_BUDGET_CAP_MS, while openai.ts's resolveTimeout() prioritizes OPENAI_TIMEOUT_MS over AGENTMEMORY_LLM_TIMEOUT_MS for back-compat.

## Facts
- Command: grep -rn 'AGENTMEMORY_LLM_TIMEOUT_MS\|function resolveTimeout' -A 6 src/providers/_fetch.ts src/providers/openai.ts 2>/dev/null | head -30
- _fetch.ts:64 reads AGENTMEMORY_LLM_TIMEOUT_MS env var with default 60000ms
- _fetch.ts:69 computes budgetMs = Math.min(ms, HARD_BUDGET_CAP_MS) as a hard cap
- openai.ts:37-39 documents AGENTMEMORY_LLM_TIMEOUT_MS as shared outbound fetch timeout across raw-fetch LLM + embedding providers, default 60000, used when OPENAI_TIMEOUT_MS is not set
- openai.ts:147 defines resolveTimeout(); lines 148-150 read OPENAI_TIMEOUT_MS first and return it if defined
- openai.ts:139 emits timeout error message advising to set OPENAI_TIMEOUT_MS or AGENTMEMORY_LLM_TIMEOUT_MS

## Concepts
- LLM timeout configuration
- environment variable precedence
- agentmemory providers

## Files
- `src/providers/_fetch.ts`
- `src/providers/openai.ts`

_Importance: 5 · Confidence: 1_
