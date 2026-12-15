---
type: file_edit
title: Update PROVIDER_LABELS in kilo_usage.py
description: Expanding mapping for Kilo provider variations
resource: agentmemory://observation/obs_mxnn730j_07a6b61537fe
tags: ["provider mapping", "label normalization", "Python dictionary", "file_edit"]
timestamp: 2026-12-14T19:05:10.915962+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 4
confidence: 0.9
---
# Summary

The script kilo_usage.py was updated to include additional provider string variations that should all be displayed with the human-readable label "Kilo". This ensures consistent UI labeling for different ways the Kilo provider might be identified.

## Facts
- Added mappings for "custom:kilocode", "kilo", and "auto" to resolve to "Kilo"
- Modified /Users/davec/.hermes/scripts/kilo_usage.py

## Concepts
- provider mapping
- label normalization
- Python dictionary

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`

_Importance: 4 · Confidence: 0.9_
