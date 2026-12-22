---
type: FileRead
title: Read tags.py CLIP tag vocabulary module
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muq2fyq6_1119b5d8b275
tags: ["CLIP zero-shot image tagging", "tag vocabulary taxonomy", "four-level precedence merge", "feedback_for_future_scans", "fileread"]
timestamp: 2026-10-01T21:48:24.842483+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

Read the tags.py module which defines the curated CLIP tag vocabulary and taxonomy contract for image tagging. The file exposes ~600 short-phrase tags organized by category and implements validation, precedence merging, and downstream feedback artifacts used to learn from human corrections.

## Facts
- Read first 80 lines of tags.py, containing the TAGS list (~600 tags) for CLIP zero-shot image tagging
- Tags are organized by category; visible section covers Objects (people, animals, vehicles, buildings, nature, household items, etc.)
- Module docstring references CATEGORY_TAXONOMY.md for the editable-category CRUD layer
- Second half implements taxonomy contract: five orthogonal axes, validation of user/analyzer tags, four-level precedence merge, and feedback_for_future_scans artifact

## Concepts
- CLIP zero-shot image tagging
- tag vocabulary taxonomy
- four-level precedence merge
- feedback_for_future_scans

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
