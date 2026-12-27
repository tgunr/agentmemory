---
type: discovery
title: XMP sidecar naming convention and commit history check
description: Investigated git history for make_derived_tag and compared XMP filename logic in upstream/main vs fork imgtagplus/metadata.py
resource: agentmemory://observation/obs_muqkuedy_ae25f4641b59
tags: ["XMP sidecar files", "Git history search (git log -S)", "sidecar_path_for_image helper", "metadata.py XMP naming convention", "discovery"]
timestamp: 2026-10-02T06:23:31.412111+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 3
confidence: 1
---
# Summary

A terminal investigation checked whether a make_derived_tag commit exists in repo history and compared XMP sidecar file naming between upstream and the fork. Both use the image stem plus ".xmp" for sidecar filenames, with the fork introducing a reusable sidecar_path_for_image helper. This matters for ensuring tag/persistence changes don't break XMP sidecar path expectations.

## Facts
- Git search for 'make_derived_tag' returned only commit d2bf600 "wip: checkpoint tag-CRUD/persistence work + in-flight sibling changes" (limited to head -5)
- Upstream imgtagplus/metadata.py defines XMP namespaces at lines 22-23 (xmp, xmpMM) and write_xmp at line 32; it writes sidecar as image_path.stem + ".xmp" at line 61
- Fork imgtagplus/metadata.py uses the same stem-based naming (line 72) and adds a new helper sidecar_path_for_image at line 89 that returns sidecar_dir / f"{image_path.stem}.xmp"

## Concepts
- XMP sidecar files
- Git history search (git log -S)
- sidecar_path_for_image helper
- metadata.py XMP naming convention

## Files
- `imgtagplus/metadata.py`

_Importance: 3 · Confidence: 1_
