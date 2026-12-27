---
type: CommandRun
title: Inspected imgtagplus.tags module API
description: Ran Python introspection in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muq3i3wr_73c944a3b99e
tags: ["Python module introspection", "imgtagplus tags", "derived tag validation", "tag taxonomy", "commandrun"]
timestamp: 2026-10-01T22:18:04.486212+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

The agent ran a Python snippet to inspect the imgtagplus.tags module, printing the signature and source of make_derived_tag and listing all module-level tag functions. This confirms the derived-tag builder contract and enumerates the full tag API surface for further work.

## Facts
- make_derived_tag signature: (key: str, confidence: Any) -> dict[str, Any]
- make_derived_tag builds a validated derived-tag record and must NOT carry confirmed_by
- ALL TAGS FNS: normalize_key, label_for, validate_axis_key, validate_value_key, validate_confidence, _utc_now_iso, make_derived_tag, make_user_tag, make_override, merge_tags, hash_prefix_pattern, build_feedback_artifact, apply_feedback_at_scan, iter_axis_values, taxonomy_summary
- Command exited with code 0

## Concepts
- Python module introspection
- imgtagplus tags
- derived tag validation
- tag taxonomy

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`

_Importance: 4 · Confidence: 1_
