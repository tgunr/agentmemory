---
type: FileRead
title: Inspected tags.py axes/value lists and attempted metadata/tagger lookups
description: DXF imgtagplus-fork: tags.py structure plus grep for metadata/tagger functions
resource: agentmemory://observation/obs_muqmeevh_d35f9ed2a4c2
tags: ["tag schema", "axis normalization", "UPPER_SNAKE_CASE", "fileread"]
timestamp: 2026-10-02T07:07:04.778673+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 4
confidence: 1
---
# Summary

Read portions of tags.py to understand the tag/axis schema and normalization logic, including the five axes and their allowed value lists. Also queried metadata.py and tagger.py for sidecar/hash/tag_image signatures, but those results were truncated in the terminal output.

## Facts
- tags.py defines TAGS list of image object tags (person, dog, car, house, tree, etc.)
- _AXES tuple: process, geometry_kind, material_family, machine_context, output_intent
- normalize_key(raw) normalizes arbitrary strings to UPPER_SNAKE_CASE, returns "" for non-string/empty input
- AXES is a public re-export of _AXES; _AXIS_LOOKUP maps normalized keys to canonical lowercase axis names
- VALUE_LIST_BY_AXIS maps each axis to allowed UPPER_SNAKE values (e.g. process: PROFILE_CUT, POCKET_MILL, ENGRAVE; material_family includes WOOD, MDF, ACRYLIC, etc.)
- Grep for write_tag_sidecar/read_tag_sidecar/compute_file_hash in metadata.py and tag_image in tagger.py was included but output was truncated

## Concepts
- tag schema
- axis normalization
- UPPER_SNAKE_CASE

## Files
- `imgtagplus/tags.py`
- `imgtagplus/metadata.py`
- `imgtagplus/tagger.py`

_Importance: 4 · Confidence: 1_
