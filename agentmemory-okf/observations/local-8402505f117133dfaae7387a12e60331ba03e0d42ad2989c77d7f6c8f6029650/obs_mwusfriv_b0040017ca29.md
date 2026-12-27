---
type: file_edit
title: Added Kilo model IDs section to env-config.md
description: skill_manage patch on references/env-config.md
resource: agentmemory://observation/obs_mwusfriv_b0040017ca29
tags: ["environment configuration", "Kilo model IDs", "agent-memory-infrastructure", "LLM provider setup", "model prefix convention", "file_edit"]
timestamp: 2026-11-24T14:26:34.903239+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

A documentation patch was applied to references/env-config.md via the skill_manage tool for the agent-memory-infrastructure skill. The edit inserted a new "Kilo model IDs (tested)" section documenting which Kilo model IDs work, which don't exist, and which are BYOK-blocked, plus the API endpoint to list valid models. This clarifies model prefix conventions and provider setup for the agent memory compression feature.

## Facts
- Tool: skill_manage, action: patch, skill name: agent-memory-infrastructure
- File patched: references/env-config.md
- Added section "## Kilo model IDs (tested)" before "## Related"
- Model IDs do NOT carry the kilo/ prefix
- kilo-auto/small — WORKS (paid tier, produces valid XML, ~$0.00005/call)
- kilo-auto/free — WORKS (free tier)
- kilo-auto/balanced — does NOT exist (404)
- kilo-auto/efficient — exists but BYOK-blocked by subscription tier
- List valid models: GET https://api.kilo.ai/api/gateway/v1/models (requires Kilo JWT Bearer token)
- Patch applied successfully, operations_applied: 1

## Concepts
- environment configuration
- Kilo model IDs
- agent-memory-infrastructure
- LLM provider setup
- model prefix convention

## Files
- `references/env-config.md`

_Importance: 5 · Confidence: 1_
