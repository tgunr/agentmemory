---
type: CommandRun
title: Git diff review: XMP sidecar naming change from stem to full filename
description: 4 files changed, 258 insertions, 30 deletions
resource: agentmemory://observation/obs_muwg4024_ca69593add78
tags: ["XMP sidecar naming", "legacy migration fallback", "file collision prevention", "metadata sidecar", "commandrun"]
timestamp: 2026-10-06T08:57:38.377577+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 7
confidence: 1
---
# Summary

A git diff reveals a significant change to XMP sidecar file naming. Previously sidecars used the bare stem (panel.xmp), causing collisions between assets sharing a stem but differing in extension. Now sidecars use the full filename (panel.png.xmp), matching Adobe convention and JSON sidecar pattern. Legacy stem-based sidecars are still read via fallback and merged on write without deletion.

## Facts
- XMP sidecars now named from full asset filename: panel.png → panel.png.xmp (was panel.xmp)
- New constant XMP_SIDECAR_SUFFIX = ".xmp" added in imgtagplus/metadata.py
- New function _canonical_xmp_path uses full filename instead of bare stem
- New function resolve_xmp_path handles legacy fallback: reads legacy stem.xmp when canonical panel.png.xmp missing
- Legacy migration on write: write_xmp merges legacy tags into new canonical sidecar; legacy file not deleted
- overwrite=True starts clean slate in canonical sidecar, does not adopt legacy tags
- Fallback only triggers when canonical sidecar missing; once written, legacy file is inert
- docs/CLASSIFICATION.md updated with new sidecar naming and legacy migration policy
- tests/test_app_runtime.py and tests/test_metadata.py updated (124 new lines in metadata tests)

## Concepts
- XMP sidecar naming
- legacy migration fallback
- file collision prevention
- metadata sidecar

## Files
- `docs/CLASSIFICATION.md`
- `imgtagplus/metadata.py`
- `tests/test_app_runtime.py`
- `tests/test_metadata.py`

_Importance: 7 · Confidence: 1_
