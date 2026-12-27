---
type: file_edit
title: Update autocomplete visibility docs with quick_commands examples
description: hermes-slash-command-dispatch reference documentation
resource: agentmemory://observation/obs_mtlmapax_449181c43d9b
tags: ["slash command dispatch", "autocomplete visibility", "quick_commands", "SKILL.md shim", "hermes-slash-command-dispatch", "file_edit"]
timestamp: 2026-09-03T14:25:38.451933+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

A documentation patch updated autocomplete-visibility.md to replace a troubleshooting symptom about /optimize with canonical examples (/route, /apply, /apply-show) that run via quick_commands but stay invisible in the / popover unless a SKILL.md shim exists. This clarifies slash command dispatch visibility behavior.

## Facts
- Edited /Users/davec/.hermes/skills/hermes-slash-command-dispatch/references/autocomplete-visibility.md
- Replaced the /optimize symptom sentence with canonical examples: /route, /apply, /apply-show
- Added that quick_commands entries won't appear in autocomplete unless a SKILL.md shim exists for each
- Patch succeeded; lint skipped for .md files

## Concepts
- slash command dispatch
- autocomplete visibility
- quick_commands
- SKILL.md shim
- hermes-slash-command-dispatch

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/references/autocomplete-visibility.md`

_Importance: 4 · Confidence: 1_
