---
type: Search
title: Found sidecar and hash functions in metadata.py
description: search_files located compute_file_hash, read_tag_sidecar, write_tag_sidecar
resource: agentmemory://observation/obs_muqni7dk_1b44b01fc47b
tags: ["sidecar metadata", "SHA-256 hash", "image taxonomy", "search"]
timestamp: 2026-10-02T07:38:01.302129+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 4
confidence: 1
---
# Summary

A search across the imgtagplus fork located three key metadata functions in metadata.py: compute_file_hash for SHA-256 digests, read_tag_sidecar for loading taxonomy sidecars, and write_tag_sidecar for writing them. These functions handle image metadata persistence via sidecar files.

## Facts
- File searched: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py
- compute_file_hash(image_path: Path) -> str at line 226 returns SHA-256 hex digest
- read_tag_sidecar(image_path: Path, output_dir: Path | None = None) -> dict[str, Any] at line 235 reads taxonomy sidecar
- write_tag_sidecar(image_path: Path, *, ...) at line 257 accepts keyword-only arguments

## Concepts
- sidecar metadata
- SHA-256 hash
- image taxonomy

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 4 · Confidence: 1_
