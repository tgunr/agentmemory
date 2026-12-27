---
type: file_edit
title: Added autocomplete-visibility reference to SKILL.md
description: Patch to hermes-slash-command-dispatch skill documentation
resource: agentmemory://observation/obs_mtf8hwmn_2888268e452f
tags: ["slash command dispatch documentation", "autocomplete visibility", "skill command registration", "file_edit"]
timestamp: 2026-08-30T03:12:42.860722+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 4
confidence: 1
---
# Summary

A patch appended a new documentation reference to SKILL.md explaining why a slash command can execute yet not appear in the autocomplete popover, detailing the complete.slash versus get_skill_commands discrepancy and verified diagnostic commands. This supplements the existing quote-nesting-repro reference in the same file.

## Facts
- Modified /Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md
- Added bullet referencing references/autocomplete-visibility.md covering complete.slash vs get_skill_commands and the stale-orphan-backend trap
- Patch succeeded; lint skipped because .md files have no linter

## Concepts
- slash command dispatch documentation
- autocomplete visibility
- skill command registration

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`

_Importance: 4 · Confidence: 1_
