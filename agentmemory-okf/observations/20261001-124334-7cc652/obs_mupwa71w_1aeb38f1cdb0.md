---
type: FileRead
title: Read taxonomy tag-editing configuration YAML
description: CATEGORY_CONFIG.yaml in imgtagplus-fork DXF project
resource: agentmemory://observation/obs_mupwa71w_1aeb38f1cdb0
tags: ["taxonomy configuration", "tag editing axes and value lists", "YAML configuration", "tag precedence and confirmation rules", "CATEGORIA_CONFIG", "fileread"]
timestamp: 2026-10-01T18:55:58.002373+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 4
confidence: 1
---
# Summary

Read the CATEGORY_CONFIG.yaml taxonomy configuration file, which defines tag-editing axes, value lists, precedence rules, deletion behavior, and confirmation rules for a DXF/imgtag-plus workflow. The file is version 0.1, not loaded at runtime, and serves as reference for two child tasks. It establishes the structured taxonomy used for classifying manufactured parts by process, geometry, material, machine context, and output intent.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml
- File size: 2444 bytes, 89 lines, YAML format, not loaded by runtime
- Taxonomy version: 0.1; key_format: UPPER_SNAKE_CASE; label_format: Title Case
- Axes defined: process (required_for_classifier), geometry_kind, material_family (default UNKNOWN), machine_context (nullable), output_intent (nullable)
- Precedence order: user_tags.confirmed_by=user, user_overrides, user_tags.confirmed_by=unvetted, derived_tags
- Delete behavior persists to user_deletions and suppresses axis values from future derived_tags scans
- Referenced by child tasks t_5dcb6595 and t_f8d7ce26

## Concepts
- taxonomy configuration
- tag editing axes and value lists
- YAML configuration
- tag precedence and confirmation rules
- CATEGORIA_CONFIG

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_CONFIG.yaml`

_Importance: 4 · Confidence: 1_
