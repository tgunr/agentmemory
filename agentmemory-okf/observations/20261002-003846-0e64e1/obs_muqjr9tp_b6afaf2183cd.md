---
type: Search
title: Trace derived_tags usage and inspect write_xmp signature
description: grep for derived_tags= across imgtagplus/*.py plus write_xmp definition in metadata.py
resource: agentmemory://observation/obs_muqjr9tp_b6afaf2183cd
tags: ["derived tags", "XMP sidecar", "dc:subject keywords", "tag merge logic", "metadata writing", "search"]
timestamp: 2026-10-02T05:53:05.914110+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 4
confidence: 1
---
# Summary

The agent grepped for derived_tags= to map where derived tags flow through the codebase (server response building and tags.py merge logic), then inspected the write_xmp function in metadata.py. This establishes that write_xmp handles only dc:subject keywords with merge/overwrite semantics and lacks a derived_tags argument, which is relevant if derived tags need to be persisted to XMP sidecars.

## Facts
- derived_tags= referenced at imgtagplus/server.py:378 (derived_tags=sidecar.get("derived_tags"))
- derived_tags referenced in imgtagplus/tags.py:525, :613 (return merge_tags(derived_tags=derived_tags)), :648 (derived_tags=derived_tags)
- write_xmp is defined at imgtagplus/metadata.py:43
- Signature: write_xmp(image_path: Path, tags: Sequence[str], output_dir: Path | None = None, overwrite: bool = False) -> Path
- write_xmp writes/merges an XMP sidecar for the image; tags go into dc:subject; output_dir defaults to image's directory; overwrite=True replaces existing tags instead of merging; returns absolute path to the .xmp file
- Note: write_xmp currently only accepts tags, no derived_tags parameter

## Concepts
- derived tags
- XMP sidecar
- dc:subject keywords
- tag merge logic
- metadata writing

## Files
- `imgtagplus/server.py`
- `imgtagplus/tags.py`
- `imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_
