---
type: CommandRun
title: Inspected imgtagplus tag normalization and hash pattern utilities
description: Ran Python one-liner in imgtagplus-fork venv to print VALUE_LIST_BY_AXIS and test hash_prefix_pattern / normalize_key
resource: agentmemory://observation/obs_muqhxdx7_6c8ffb6a4c68
tags: ["Python package inspection", "tag normalization", "hash prefix pattern", "VALUE_LIST_BY_AXIS", "commandrun"]
timestamp: 2026-10-02T05:01:51.929617+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 4
confidence: 1
---
# Summary

The developer inspected the imgtagplus-fork tag module to confirm how hash prefixes are patterned (uppercase first 8 hex chars plus wildcard) and how keys are normalized (uppercased). This read-only command verified expected tag-axis vocabularies and normalization behavior without modifying any files.

## Facts
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork
- Command: .venv/bin/python -c importing imgtagplus.tags (VALUE_LIST_BY_AXIS, hash_prefix_pattern, normalize_key)
- VALUE_LIST_BY_AXIS axes: process, geometry_kind, material_family, machine_context, output_intent
- hash_prefix_pattern('a1b2c3d4e5f6') returned 'A1B2C3D4*'
- normalize_key('a1b2c3d4e5f6') returned 'A1B2C3D4E5F6'
- Exit code 0, no error output
- Command was flagged by security scan as HIGH risk (nested executable body unresolved) but auto-approved

## Concepts
- Python package inspection
- tag normalization
- hash prefix pattern
- VALUE_LIST_BY_AXIS

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
