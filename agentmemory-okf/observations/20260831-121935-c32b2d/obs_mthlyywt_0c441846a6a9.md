---
type: Error
title: session-consolidation skill creation failed: description exceeds 60-char limit
description: skill_manage create action returned error on productivity category skill
resource: agentmemory://observation/obs_mthlyywt_0c441846a6a9
tags: ["session-consolidation", "chat import pipeline", "AgentMemory", "OKF bundle", "import manifest", "skill description length limit", "error"]
timestamp: 2026-08-31T19:05:26.329775+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 6
confidence: 1
---
# Summary

The user attempted to create a session-consolidation skill via skill_manage, but creation failed because the 212-character description exceeded the 60-character system-prompt budget. The skill body contains a detailed architecture for importing external AI chat histories into the OKF bundle and AgentMemory, including adapters, an import manifest to prevent duplicate imports, facet tagging rules, and AM REST API quirks. The error forces moving operational detail out of the description into the skill body while keeping the description to a single triggering sentence under 60 chars.

## Facts
- Skill name: session-consolidation; category: productivity
- Error: Description is 212 chars; new skills must fit 60-char system-prompt budget (one sentence, trigger first, ends with a period)
- Skill index truncates descriptions to 57 chars + "...", destroying routing signal
- Detail must be moved into the skill body instead of the description field
- Skill purpose: import chat-platform exports (Grok, ChatGPT, Claude, Abacus) into local OKF bundle + AgentMemory
- Pipeline: export file → OKF v0.1 markdown → AgentMemory index → facet-tag → project/archive placement
- Import manifest at ~/data/consolidated-okf/import-manifest.json guards against re-import for full-history exports (e.g., Grok)
- AM REST API at localhost:3111 requires targetType field on POST /agentmemory/facets; HTTP 200 can still carry error body, must check resp["success"]
- Scripts involved: ~/.hermes/scripts/grok_to_okf.py, okf_to_agentmemory.py, grok_tag.py, am.py

## Concepts
- session-consolidation
- chat import pipeline
- AgentMemory
- OKF bundle
- import manifest
- skill description length limit

## Files
- `~/.hermes/scripts/grok_to_okf.py`
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.hermes/scripts/grok_tag.py`
- `~/.hermes/scripts/am.py`
- `~/data/consolidated-okf/bundle/`
- `~/data/consolidated-okf/import-manifest.json`
- `~/.hermes/plans/session-consolidation-plan.md`

_Importance: 6 · Confidence: 1_
