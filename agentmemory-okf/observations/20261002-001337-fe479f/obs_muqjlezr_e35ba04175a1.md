---
type: CommandRun
title: Inspected metadata.py XMP sidecar functions
description: imgtagplus-fork project, functions for XMP paths, tag reading, and file hashing
resource: agentmemory://observation/obs_muqjlezr_e35ba04175a1
tags: ["XMP sidecar files", "image metadata reading", "SHA-256 file hashing", "archivos XMP complementarios", "commandrun"]
timestamp: 2026-10-02T05:48:32.675946+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

A terminal command inspected lines 85-100 and 216-232 of imgtagplus/metadata.py and grepped for XMP-related patterns. The output revealed three key functions: sidecar_path_for_image constructs .xmp sidecar paths from the image stem, read_xmp_tags reads sorted tags from sidecars (treating missing ones as empty), and compute_file_hash computes SHA-256 digests. This establishes the project's XMP sidecar metadata storage convention.

## Facts
- sidecar_path_for_image(image_path, output_dir=None) returns sidecar_dir / f"{image_path.stem}.xmp", using output_dir or image_path.parent as directory
- read_xmp_tags(image_path, output_dir=None) returns sorted tags from XMP sidecar; missing sidecars treated as empty metadata rather than error
- compute_file_hash(image_path) returns SHA-256 hex digest, reading file in 65536-byte chunks
- XMP sidecar naming convention uses image stem plus .xmp extension, written to output_dir or image directory
- File inspected: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py

## Concepts
- XMP sidecar files
- image metadata reading
- SHA-256 file hashing
- archivos XMP complementarios

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
