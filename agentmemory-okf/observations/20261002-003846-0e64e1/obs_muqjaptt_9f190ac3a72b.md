---
type: discovery
title: Unvetted tag taxonomy rules found in CATEGORY_TAXONOMY.md
description: Searched imgatplus-fork repo for CATEGORY_TAXONOMY references and unvetted tag behavior
resource: agentmemory://observation/obs_muqjaptt_9f190ac3a72b
tags: ["tag taxonomy", "unvetted tags", "taxonomy promotion", "user_tags vs derived_tags", "discovery"]
timestamp: 2026-10-02T05:40:13.502759+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

Searched the imgatplus-fork repository for CATEGORY_TAXONOMY documentation and unvetted tag references. Found that the taxonomy distinguishes unvetted user-added tags (stored only in user_tags) from promoted tags (moved to derived_tags with taxonomy_owner confirmation). This defines the tag vetting and promotion lifecycle in the project.

## Facts
- Repo contains markdown docs: BASELINE.md, CATEGORY_TAXONOMY.md, CHANGELOG.md, CONTRIBUTING.md, README.md, SPEC.md
- CATEGORY_TAXONOMY.md line 39: User-added unvetted tags are marked user_added=unvetted until promoted and live only in user_tags
- CATEGORY_TAXONOMY.md line 91: Promoting an unvetted user tag to axis value list changes user_tags to derived_tags with confirmed_by: taxonomy_owner

## Concepts
- tag taxonomy
- unvetted tags
- taxonomy promotion
- user_tags vs derived_tags

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/CATEGORY_TAXONOMY.md`

_Importance: 5 · Confidence: 1_
