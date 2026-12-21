---
type: file_write
title: Create README for opportunity classifier prompt templates v1
description: Wrote versioned prompt documentation to prompts/v1/README.md
resource: agentmemory://observation/obs_mxw231ca_fcad7fe65023
tags: ["prompt templates", "versioned prompts", "opportunity classifier", "str.format placeholders", "file_write"]
timestamp: 2026-12-20T16:24:05.770971+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

A README.md was created documenting the opportunity classifier prompt template system. It establishes a versioned directory structure under prompts/v1/ where each version is independently loaded at runtime by prompts.py, preventing silent behaviour changes in running jobs. The file specifies the expected input placeholders and the strict JSON-only output contract for the model.

## Facts
- Created file: /home/davec/.hermes/kanban/workspaces/t_2f9f127b/opportunity_scanner/prompts/v1/README.md
- 613 bytes written, directories created, verified true, no lint for .md
- Templates use Python str.format() placeholders: {source}, {title}, {url}, {created}, {text}
- Model must answer with ONLY a JSON object (no markdown fences or prose) for deterministic parsing
- Versioning strategy: bumping directory name (v2, v3, ...) creates an independently versioned prompt set; classifier never silently changes prompting behaviour

## Concepts
- prompt templates
- versioned prompts
- opportunity classifier
- str.format placeholders

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b/opportunity_scanner/prompts/v1/README.md`

_Importance: 5 · Confidence: 1_
