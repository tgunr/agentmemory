---
type: Search
title: Search for taxonomy patterns in tags_view.py
description: Finding CLIP tag vocabulary and taxonomy axis definitions
resource: agentmemory://observation/obs_muqm4ten_c6fc7b6e8bfa
tags: ["CLIP zero-shot tagging", "taxonomy contract", "orthogonal axes", "UPPER_SNAKE case", "digital asset management", "search"]
timestamp: 2026-10-02T06:59:37.053712+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 6
confidence: 1
---
# Summary

The search identified the structure of the tag vocabulary and taxonomy management within tags_view.py. It reveals how CLIP-compatible tags are organized and how the taxonomy axes are programmatically defined and validated.

## Facts
- File /tmp/tags_view.py contains a curated tag vocabulary for CLIP zero-shot image tagging.
- The module implements a taxonomy contract with five orthogonal axes.
- The axes are: process, geometry_kind, material_family, machine_context, and output_intent.
- The taxonomy is mirrored from CATEGORY_CONFIG.yaml to allow validation without disk I/O.
- VALUE_LIST_BY_AXIS provides allowed UPPER_SNAKE keys for each axis.

## Concepts
- CLIP zero-shot tagging
- taxonomy contract
- orthogonal axes
- UPPER_SNAKE case
- digital asset management

## Files
- `/tmp/tags_view.py`

_Importance: 6 · Confidence: 1_
