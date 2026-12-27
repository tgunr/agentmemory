---
type: file_write
title: Create session-consolidation skill for AI chat import pipeline
description: skill_manage action=create, category productivity
resource: agentmemory://observation/obs_mthlzjlo_01c1c0307f9d
tags: ["session consolidation", "AI chat import", "OKF markdown", "AgentMemory", "import manifest", "Grok export adapter", "idempotent re-import", "file_write"]
timestamp: 2026-08-31T19:05:53.137611+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 5
confidence: 1
---
# Summary

A session-consolidation skill was created documenting how to import Grok/ChatGPT/Claude/Abacus chat exports into the local OKF+AgentMemory stack. The skill defines an idempotent pipeline using an import manifest to prevent duplicate imports on full-history re-exports, with platform-specific adapters and facet tagging. It was created successfully but carries advisory lint warnings about missing metadata conventions and a missing When to Use section.

## Facts
- Skill 'session-consolidation' created in category productivity at /Users/davec/.hermes/skills/productivity/session-consolidation/SKILL.md
- Pipeline: export file → OKF v0.1 markdown → AgentMemory index → facet-tag → project/archive placement
- Import manifest at ~/data/consolidated-okf/import-manifest.json guards against full-history re-exports; adapters skip ids in imported_ids[]
- Grok adapter specifics: _id field (not id), Mongo epoch ms timestamps, response.message can be dict or string, workspace_id=None
- AM REST API quirk: POST /agentmemory/facets requires targetType: "memory"; HTTP 200 can carry error body, always check resp["success"]
- Lint warnings: missing version/author/license/metadata.hermes, shell-utility-reference for ls, missing ## When to Use section

## Concepts
- session consolidation
- AI chat import
- OKF markdown
- AgentMemory
- import manifest
- Grok export adapter
- idempotent re-import

## Files
- `/Users/davec/.hermes/skills/productivity/session-consolidation/SKILL.md`

_Importance: 5 · Confidence: 1_
