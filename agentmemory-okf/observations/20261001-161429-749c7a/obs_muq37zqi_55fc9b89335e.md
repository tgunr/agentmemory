---
type: FileRead
title: Inspect app.py TAGS usage and pipeline entry point
description: Routine exploration of imgtagplus/app.py
resource: agentmemory://observation/obs_muq37zqi_55fc9b89335e
tags: ["tag pipeline", "precompute_tag_embeddings", "fileread"]
timestamp: 2026-10-01T22:10:12.517718+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 3
confidence: 1
---
# Summary

Developer grepped for TAGS/derived_tags/profile_cut/classify references and viewed app.py lines 79-120 to understand how tags flow into the tagging pipeline. The inspection confirms TAGS is centralized in imgtagplus.tags and consumed by the tagger via precompute_tag_embeddings.

## Facts
- TAGS is imported from imgtagplus.tags at app.py line 30
- TAGS passed to tagger at line 44 and to tagger.precompute_tag_embeddings at line 180
- run() function defined around line 92, sets up logging and records run_started_at

## Concepts
- tag pipeline
- precompute_tag_embeddings

## Files
- `imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
