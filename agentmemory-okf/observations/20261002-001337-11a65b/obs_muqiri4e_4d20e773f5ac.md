---
type: file_write
title: Wrote probe script to introspect imgtagplus tags/metadata APIs
description: Diagnostic script at /tmp/probe0.py inspecting signatures, constants, and UNCATEGORIZED usage
resource: agentmemory://observation/obs_muqiri4e_4d20e773f5ac
tags: ["API introspection", "tag sidecar merge", "feedback artifacts", "UNCATEGORIZED taxonomy fallback", "probe script", "file_write"]
timestamp: 2026-10-02T05:25:17.052016+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 4
confidence: 1
---
# Summary

A probe script was written to introspect the forked imgtagplus package: enumerating exported tag/metadata function signatures, module-level constants, server/app helper signatures, and searching for UNCATEGORIZED references. This is groundwork for a tagging feature change, likely removing or replacing an UNCATEGORIZED fallback and wiring through feedback artifacts and sidecars.

## Facts
- Wrote 1833 bytes to /tmp/probe0.py (resolved: /private/tmp/probe0.py); dirs created, verified, lint ok
- Script inserts /Users/davec/Desktop/DXF/imgtagplus-fork on sys.path and imports imgtagplus tags as T, metadata as M
- Probes tags: taxonomy_summary(), uppercase module constants, and signatures of merge_sidecar, merge_tags, make_user_tag, make_override, make_deletion, _deletion_axis, build_feedback_artifact, apply_feedback_at_scan, validate_axis_key, normalize_axis_key, make_derived_tag, taxonomy_summary (prints *** MISSING *** if absent)
- Probes metadata: write_tag_sidecar, read_tag_sidecar, tag_sidecar_path_for_image, _get_image_lock, write_xmp, compute_file_hash
- Probes server helpers _tag_view, _load_tag_state, _save_tag_state, _require_image_file, _check_rate_limit and app helper _refresh_scan_feedback
- Runs grep -rn "UNCATEGORIZED" over the imgtagplus package to detect hardcoded catch-all category

## Concepts
- API introspection
- tag sidecar merge
- feedback artifacts
- UNCATEGORIZED taxonomy fallback
- probe script

## Files
- `/tmp/probe0.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus`

_Importance: 4 · Confidence: 1_
