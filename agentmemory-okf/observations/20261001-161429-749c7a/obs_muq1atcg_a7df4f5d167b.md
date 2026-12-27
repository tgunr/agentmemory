---
type: FileRead
title: Read tag constructors and merge_tags precedence logic
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py lines 295-393
resource: agentmemory://observation/obs_muq1atcg_a7df4f5d167b
tags: ["tag validation", "merge precedence", "derived tags", "user tags", "image classification", "fileread"]
timestamp: 2026-10-01T21:16:24.965124+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

The agent read the tag record constructors and merge engine in tags.py, which enforce a strict contract separating derived tags (confidence only) from user tags (confirmed_by only). merge_tags implements per-axis precedence with sticky human deletions, determining the effective image classification from derived tags, user tags, and overrides.

## Facts
- make_derived_tag builds validated derived-tag records with confidence but must NOT carry confirmed_by
- make_user_tag builds user-tag records with confirmed_by (from USER_CONFIRMED_BY) and set_at_utc but must NOT carry confidence
- make_override builds user-override records with old/new/reason/set_at_utc after validating axis keys
- merge_tags resolves effective classification per axis with precedence: user_tags(confirmed_by=user) > user_overrides > user_tags(unvetted/taxonomy_owner) > derived_tags
- user_deletions are sticky: deleted axes are dropped and NOT re-emitted from derived tags
- _utc_now_iso returns datetime.now(timezone.utc) without microseconds in ISO format

## Concepts
- tag validation
- merge precedence
- derived tags
- user tags
- image classification

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 3 · Confidence: 1_
