---
type: Error
title: skill_manage failed: patch operation missing required name field
description: Attempted to patch SKILL.md and write references/kilo-aux-models.md
resource: agentmemory://observation/obs_muju60bz_2fdf80077fab
tags: ["skill management", "kilo.jsonc configuration", "Hermes aux_models mirroring", "documentation maintenance", "error"]
timestamp: 2026-09-27T13:10:06.378872+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

A skill_manage call attempted to patch SKILL.md to link a new reference and write references/kilo-aux-models.md with Kilo aux-model mirroring documentation. The call failed because the patch operation lacked the required 'name' field identifying the target skill, so neither operation executed. The intended documentation covers kilo.jsonc config precedence, Apple FM tool-call limits, and a kilo debug/run verification checklist.

## Facts
- Tool: skill_manage, hook: post_tool_call; result: success=false, error="operations[0] needs a 'name' (the skill it targets)."
- Operation 0: patch SKILL.md to add `references/kilo-aux-models.md` to the Linked references section; missing required 'name' field.
- Operation 1: write_file references/kilo-aux-models.md documenting Hermes aux_models → kilo.jsonc knob mapping, config precedence, Apple FM provider gotcha, and verification checklist.
- Kilo config facts: one global config ~/.config/kilo/kilo.jsonc (JSON5); ~/.config/kilo/kilo.json deep-merged at lower precedence; duplicate keys — last occurrence wins.
- Apple FM server on :8001 caps requests at 56 tools; main agent sends ~484 MCP tools causing "Invalid request" error; compaction/title agents send no tools so apple-fm works there.
- Backup referenced: ~/.config/kilo/kilo.jsonc.bak-aux-20260927.
- No changes were applied because the call failed validation.

## Concepts
- skill management
- kilo.jsonc configuration
- Hermes aux_models mirroring
- documentation maintenance

## Files
- `SKILL.md`
- `references/kilo-aux-models.md`

_Importance: 4 · Confidence: 1_
