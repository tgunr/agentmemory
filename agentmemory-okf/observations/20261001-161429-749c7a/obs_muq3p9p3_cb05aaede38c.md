---
type: FileRead
title: Tagging module API reference and merge_tags source
description: /tmp/tagapi.txt
resource: agentmemory://observation/obs_muq3p9p3_cb05aaede38c
tags: ["tag sidecar", "tag merge precedence", "sticky deletion", "fileread"]
timestamp: 2026-10-01T22:23:38.579085+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

The file exposes the tagging sidecar API and the full merge_tags implementation. It establishes the precedence rules and sticky-deletion contract that callers must rely on when resolving effective tags for an image.

## Facts
- Read /tmp/tagapi.txt (truncated at 275 lines) containing signatures for 12 functions: merge_tags, make_user_tag, make_override, validate_axis_key, validate_value_key, normalize_key, label_for, hash_prefix_pattern, write_tag_sidecar, read_tag_sidecar, compute_file_hash, sidecar_path_for_image.
- merge_tags resolves effective classification per axis with precedence: user-confirmed tags > user_overrides > unvetted/taxonomy_owner user tags > derived tags (below DERIVED_CONFIDENCE_THRESHOLD suppressed).
- Axes listed in user_deletions are dropped and not re-emitted from derived tags (sticky human deletion).
- merge_tags returns {} when nothing survives; contract forbids synthesizing an UNCATEGORIZED placeholder.

## Concepts
- tag sidecar
- tag merge precedence
- sticky deletion

## Files
- `/tmp/tagapi.txt`

_Importance: 4 · Confidence: 1_
