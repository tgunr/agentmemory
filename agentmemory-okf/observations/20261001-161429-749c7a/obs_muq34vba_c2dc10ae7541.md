---
type: CommandRun
title: Inspected merge_tags source
description: Printed first 1200 chars of imgtagplus.tags.merge_tags
resource: agentmemory://observation/obs_muq34vba_c2dc10ae7541
tags: ["tag merge precedence", "sticky deletions", "classification resolution", "commandrun"]
timestamp: 2026-10-01T22:07:46.818191+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

The inspection exposed the core tag-resolution logic and its precedence rules. It confirms deletion stickiness and the empty-result contract, which are relevant for understanding classification behavior.

## Facts
- Command ran in /Users/davec/Desktop/DXF/imgtagplus-fork using .venv/bin/python.
- merge_tags accepts derived_tags, user_tags, user_overrides, and user_deletions mappings/iterables.
- Precedence per axis: confirmed user tags, user overrides, unvetted/taxonomy-owner user tags, then derived tags below threshold.
- Axes listed in user_deletions are dropped and not re-emitted from derived tags.
- Function returns {} when nothing survives and forbids synthesizing an UNCATEGORIZED placeholder.

## Concepts
- tag merge precedence
- sticky deletions
- classification resolution

## Files
- `imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
