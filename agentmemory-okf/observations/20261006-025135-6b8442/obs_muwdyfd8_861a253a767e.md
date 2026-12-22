---
type: FileRead
title: Read ImgTagPlus specification document
description: /Users/davec/Desktop/DXF/imgtagplus-fork/SPEC.md
resource: agentmemory://observation/obs_muwdyfd8_861a253a767e
tags: ["XMP sidecar files", "AI image tagging", "CLIP zero-shot tagging", "Florence-2 caption-driven keyword extraction", "DAM workflow", "web UI security headers", "origin validation", "fileread"]
timestamp: 2026-10-06T07:57:19.046522+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

Read the ImgTagPlus SPEC.md document, which defines the architecture and behavior of a local-first image tagging tool. The specification covers execution modes, input handling, AI tagging backends (CLIP and Florence-2), XMP sidecar management, viewer behavior, security controls, and error handling. This provides the foundational requirements for understanding the codebase.

## Facts
- ImgTagPlus is a local-first image-tagging tool that writes keywords to XMP sidecar files for DAM workflows
- Supported execution modes: headless CLI and local web UI on 127.0.0.1:5000; web UI is not path-restricted
- Supported image extensions: .jpg, .jpeg, .png, .webp, .tiff, .tif, .bmp, .gif
- Tagging backends: clip (zero-shot), florence-2-base, florence-2-large; threshold clamped 0.0-1.0, max_tags clamped 1-200
- XMP sidecars written alongside images by default; existing tags merged unless --overwrite; malformed XMP ignored with warning
- Security: X-Frame-Options DENY, X-Content-Type-Options nosniff, restrictive CSP, origin validation for POST/PUT/DELETE, rate limiting, SSE limited to 5 clients
- Florence-2 trust_remote_code only enabled for model IDs in pinned revision allowlist
- Headless CLI returns non-zero exit code on scan or model load failure

## Concepts
- XMP sidecar files
- AI image tagging
- CLIP zero-shot tagging
- Florence-2 caption-driven keyword extraction
- DAM workflow
- web UI security headers
- origin validation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/SPEC.md`

_Importance: 5 · Confidence: 1_
