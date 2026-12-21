---
type: file_write
title: Wrote probe_bare_del.py test script for sidecar deletion merge behavior
description: Isolated check of bare-string user_deletions through write_tag_sidecar merge paths
resource: agentmemory://observation/obs_muqj2eu1_c1c3ec3c700b
tags: ["sidecar metadata merge", "Python probe/test script", "import resolution error", "file_write"]
timestamp: 2026-10-02T05:33:46.006602+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 5
confidence: 1
---
# Summary

A diagnostic Python probe was written to verify how bare-string user_deletions behave through write_tag_sidecar merge operations and whether they suppress derived tag axes in merge_sidecar output. The script simulates scan writes, explicit deletions, unrelated user_tag writes, and re-derivation of the same tag. LSP could not resolve the imgtagplus imports, indicating the package is not installed in the probe environment.

## Facts
- File written to /Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_bare_del.py (1285 bytes, directories created, verified)
- Probe writes a fake JPEG sidecar, applies derived_tags, user_deletions=["material_family"], user_tags, then re-applies derived_tags, checking merge_sidecar effective axes
- LSP diagnostics report missing imports: imgtagplus.metadata and imgtagplus.tags (reportMissingImports, Pyright)
- Test questions whether bare-string deletions survive unrelated writes and suppress derived tag axes in merged output

## Concepts
- sidecar metadata merge
- Python probe/test script
- import resolution error

## Files
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_bare_del.py`

_Importance: 5 · Confidence: 1_
