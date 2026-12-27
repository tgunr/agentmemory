---
type: file_edit
title: Patched turboquant-model-switch skill metadata and usage section
description: skill_manage patch action on turboquant-model-switch
resource: agentmemory://observation/obs_mta7vpha_3c27ef7b0c8c
tags: ["skill metadata frontmatter", "skill patching", "local LLM serving", "Hermes gateway configuration", "file_edit"]
timestamp: 2026-08-26T14:56:36.283737+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

The turboquant-model-switch skill was patched via skill_manage to enrich its frontmatter with version, author, license, and Hermes-specific metadata including tags and related skills. The usage section was renamed from "Trigger" to "When to Use" and expanded to clarify scenarios where the gateway must point at a local :8000 serve instead of a cloud model.

## Facts
- Tool: skill_manage, action: patch, skill: turboquant-model-switch
- Added frontmatter fields: version: 1, author: davec, license: MIT
- Added metadata.hermes with tags [mlops, local-llm, hermes, turboquant] and related_skills [local-llm-hermes-serving, turboquant-mlx-run, turboquant-mlx-serving]
- Renamed section header from "## Trigger" to "## When to Use"
- Added note that gateway may show cloud model even when local :8000 serve is up
- Patch reported success: true, 1 replacement

## Concepts
- skill metadata frontmatter
- skill patching
- local LLM serving
- Hermes gateway configuration

## Files
- `turboquant-model-switch/SKILL.md`

_Importance: 4 · Confidence: 1_
