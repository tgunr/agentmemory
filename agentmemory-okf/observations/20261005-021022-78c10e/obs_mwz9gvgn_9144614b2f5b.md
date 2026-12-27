---
type: CommandRun
title: Git diff reveals taxonomy JS additions to main.js
description: imgtagplus project at /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_mwz9gvgn_9144614b2f5b
tags: ["git diff", "frontend taxonomy", "localStorage", "DXF", "imgtagplus", "Quick-Chips", "JavaScript", "commandrun"]
timestamp: 2026-11-27T17:34:24.839740+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

A terminal git diff command was executed in the imgtagplus DXF project, showing that main.js was substantially modified to embed client-side taxonomy data and recent-tag persistence. The additions mirror server-side taxonomy from tags.py as a frontend fallback, enabling Quick-Chips to render before the /api/taxonomy endpoint responds. The command also investigated a deleted taxonomy-ui.css file.

## Facts
- Tool: terminal, task_id: 20261005_021022_78c10e, duration_ms: 213, status: ok
- Command ran git diff for imgtagplus/static/main.js and imgtagplus/static/taxonomy-ui.css
- Diff adds ~156 lines to main.js starting at line 771 inside DOMContentLoaded listener
- New constants: AXIS_SHORT_LABELS, FALLBACK_AXIS_VALUES, FALLBACK_AXIS_LABELS for 5 axes (process, geometry_kind, material_family, machine_context, output_intent)
- FALLBACK_AXIS_VALUES mirrors server-side VALUE_LIST_BY_AXIS from tags.py so Quick-Chips render before /api/taxonomy responds
- New functions: titleizeKey, axisValueLabel, seedFallbackTaxonomy, loadRecentTags, persistRecentTags
- Recent tags persist to localStorage key 'imgtagplus-recent-tags', capped at 30 items
- Command also attempted git show HEAD for 'imgtagplus/static/taxonomy-ui 2.css' (deleted file check)

## Concepts
- git diff
- frontend taxonomy
- localStorage
- DXF
- imgtagplus
- Quick-Chips
- JavaScript

## Files
- `imgtagplus/static/main.js`
- `imgtagplus/static/taxonomy-ui.css`

_Importance: 5 · Confidence: 1_
