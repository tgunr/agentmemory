---
type: Search
title: Search for sidecar tag writing and axis classification in imgtagplus
description: grep across imgtagplus package for write_tag_sidecar, derived_tags, AXES, TAGS, classify
resource: agentmemory://observation/obs_muqiufjm_6aa7ff977378
tags: ["sidecar metadata", "derived tags", "axis classification", "imgtagplus", "search"]
timestamp: 2026-10-02T05:27:33.680786+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

A grep search mapped where tag sidecars are written (write_tag_sidecar in metadata.py, called from app.py and server.py) and how derived_tags flows through the app and server. It also located the AXES tuple, _AXIS_LOOKUP, and VALUE_LIST_BY_AXIS in tags.py, confirming the axis/classification infrastructure, while finding no TAGS definition or classify-family helpers by the searched patterns.

## Facts
- write_tag_sidecar is defined in imgtagplus/metadata.py:257 and called in imgtagplus/app.py:85 and imgtagplus/server.py:376
- derived_tags is read in imgtagplus/app.py:66 and server.py:354/378; stored key in metadata.py:207
- _AXES tuple and AXES alias defined in imgtagplus/tags.py at lines 186 and 214; _AXIS_LOOKUP at line 217
- VALUE_LIST_BY_AXIS defined in tags.py:220; validate_axis_key used at lines 271-285
- No TAGS = definition matched the grep pattern across imgtagplus/*.py
- No classify/axis_for/VALUE_TO_AXIS/tags_to_axes matches found

## Concepts
- sidecar metadata
- derived tags
- axis classification
- imgtagplus

## Files
- `imgtagplus/app.py`
- `imgtagplus/metadata.py`
- `imgtagplus/server.py`
- `imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
