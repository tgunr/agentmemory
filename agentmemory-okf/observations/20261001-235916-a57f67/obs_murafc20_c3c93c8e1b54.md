---
type: CommandRun
title: Token audit shows fixed overhead dominates requests
description: hermes-config-audit token_audit.py summary over 40 captured requests
resource: agentmemory://observation/obs_murafc20_c3c93c8e1b54
tags: ["token audit", "fixed overhead", "tool schemas", "system prompt", "Skills section", "commandrun"]
timestamp: 2026-10-02T18:19:38.565225+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

The audit of 40 captured preflight requests found that fixed overhead consumes nearly half of each request's tokens. Conversation content remains the largest single category, but tool schemas and the Skills section are major contributors to baseline cost.

## Facts
- 40 captured requests, all with dump reason preflight
- Average per request: tool schemas 23,106 tokens, system prompt 9,762 tokens, conversation 37,201 tokens, total 70,069 tokens
- Fixed overhead is 32,868 tokens, or 47% of every request
- Largest system-prompt section is Skills at 7,022 tokens

## Concepts
- token audit
- fixed overhead
- tool schemas
- system prompt
- Skills section

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py`

_Importance: 4 · Confidence: 1_
