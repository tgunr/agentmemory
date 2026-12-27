---
type: discovery
title: Explored imgtagplus.tags module structure
description: Inspected TAGS, make_derived_tag, threshold, and AXES
resource: agentmemory://observation/obs_muq35sld_8ee660d10bcc
tags: ["taxonomy", "derived tags", "confidence threshold", "axes", "discovery"]
timestamp: 2026-10-01T22:08:29.948602+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

Inspected the imgtagplus tags module to understand taxonomy structure. The module exposes 700 tags, a derived-tag factory with confidence validation, a 0.25 confidence threshold, and five axes including a profile cut value.

## Facts
- TAGS is a list of 700 items
- make_derived_tag returns dict with key, label, confidence; canonicalizes key via normalize_key and validates confidence
- Derived tags carry confidence and must not carry confirmed_by
- DERIVED_CONFIDENCE_THRESHOLD is 0.25
- AXES tuple: ('process', 'geometry_kind', 'material_family', 'machine_context', 'output_intent')
- PROFILE_CUT is a valid value in one of the axes

## Concepts
- taxonomy
- derived tags
- confidence threshold
- axes

## Files
- `imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
