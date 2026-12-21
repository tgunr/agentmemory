---
type: CommandRun
title: Inspected imgtagplus branches, CLIP tags, and category configs
description: Repository inspection of /Users/davec/Desktop/DXF/imgtagplus
resource: agentmemory://observation/obs_muztjc6n_c280eaa6d1ee
tags: ["CLIP zero-shot image tagging", "tag vocabulary taxonomy", "category CRUD", "four-level precedence merge", "feedback_for_future_scans", "git branches", "commandrun"]
timestamp: 2026-10-08T17:36:47.467505+00:00
source: agentmemory
session_id: 20261008_123109_5e5bc2
importance: 6
confidence: 1
---
# Summary

Inspected the imgtagplus repository to map branches and understand its tagging and taxonomy code. tags.py contains a roughly 600-tag CLIP vocabulary and a taxonomy CRUD layer with five axes, validation, precedence merge, and a feedback artifact; two CATEGORY config YAMLs exist, with the command exiting 1 likely from an unmatched .yml glob.

## Facts
- Local branches include feature/classification, feedback-option-a, fix/ui-origin-and-hf-cache, and main; remotes include origin and upstream main, plus origin/upstream sync/uncommitted-2026-06-02 and dependabot branches for npm packages and pip transformers.
- imgtagplus/tags.py header states it provides a curated CLIP zero-shot image tagging vocabulary plus an editable-category CRUD layer defined by CATEGORY_TAXONOMY.md.
- TAGS is a list[str] of roughly 600 tags organized by category, starting with Objects such as person, man, woman, dog, car, house, tree, and mountain.
- The docstring also specifies five orthogonal taxonomy axes, validation of user/analyzer tags, a four-level precedence merge, and a feedback_for_future_scans artifact for downstream learning from human corrections.
- Category config files present: CATEGORY_CONFIG 2.yaml (mode 600, 2444 bytes, Oct 7 05:17) and CATEGORY_CONFIG.yaml (mode 644, 2444 bytes, Oct 6 09:12); no matching .yml files were shown and the command exited 1.

## Concepts
- CLIP zero-shot image tagging
- tag vocabulary taxonomy
- category CRUD
- four-level precedence merge
- feedback_for_future_scans
- git branches

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/tags.py`
- `/Users/davec/Desktop/DXF/imgtagplus/CATEGORY_CONFIG 2.yaml`
- `/Users/davec/Desktop/DXF/imgtagplus/CATEGORY_CONFIG.yaml`

_Importance: 6 · Confidence: 1_
