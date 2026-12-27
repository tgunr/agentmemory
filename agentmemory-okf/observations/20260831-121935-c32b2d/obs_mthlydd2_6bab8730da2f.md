---
type: Error
title: skill_manage create rejected: description exceeds 60-char budget
description: session-consolidation skill creation attempt failed
resource: agentmemory://observation/obs_mthlydd2_6bab8730da2f
tags: ["skill management", "session consolidation", "AI chat history import", "OKF bundle", "AgentMemory", "import manifest", "error"]
timestamp: 2026-08-31T19:04:58.400973+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 4
confidence: 1
---
# Summary

The user attempted to create a "session-consolidation" skill via skill_manage, but creation was rejected because the description field was 215 characters, exceeding the 60-character system-prompt budget. The skill body contains a complete multi-step pipeline for importing AI chat histories into the local knowledge stack (OKF bundle, AgentMemory index, project/archive placement), but the description must be shortened to a single sentence under 60 chars with all detail moved into the body.

## Facts
- Tool: skill_manage, action: create, category: productivity
- Skill name: session-consolidation
- Error: Description is 215 chars; new skills must fit 60-char system-prompt budget (one sentence, trigger first, ends with a period)
- Skill index truncates descriptions to 57 chars + "...", destroying routing signal
- Fix: move detail into the skill body; keep description under 60 chars
- Skill purpose: import AI chat histories (Grok, ChatGPT, Claude, Abacus) into local OKF bundle + AgentMemory + Hermes projects
- Pipeline: export file → OKF v0.1 markdown → AgentMemory index → facet-tag → project/archive file placement
- Import manifest at ~/data/consolidated-okf/import-manifest.json guards against full-history re-exports
- Grok adapter specifics: _id not id, Mongo epoch ms, response.message dict or string, workspace_id=None

## Concepts
- skill management
- session consolidation
- AI chat history import
- OKF bundle
- AgentMemory
- import manifest

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/data/consolidated-okf/bundle/`
- `~/data/consolidated-okf/import-manifest.json`
- `~/.hermes/scripts/grok_to_okf.py`
- `~/.hermes/scripts/grok_tag.py`
- `~/.hermes/scripts/am.py`
- `~/.hermes/plans/session-consolidation-plan.md`

_Importance: 4 · Confidence: 1_
