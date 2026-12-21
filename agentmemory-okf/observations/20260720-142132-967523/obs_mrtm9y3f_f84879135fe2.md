---
type: discovery
title: Investigated agentmemory viewer serving paths in dist build
description: Checked md5 of src/viewer/index.html and how dist/index.mjs resolves viewer assets
resource: agentmemory://observation/obs_mrtm9y3f_f84879135fe2
tags: ["agentmemory viewer", "dist/index.mjs bundle", "static file path resolution", "viewer security config (AGENTMEMORY_VIEWER_HOST, AGENTMEMORY_SECRET, VIEWER_ALLOWED_HOSTS)", "bearer token auth for viewer", "discovery"]
timestamp: 2026-07-20T19:27:47.928350+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 4
confidence: 1
---
# Summary

A diagnostic command was run in the agentmemory repo to verify whether the bundled dist build serves the viewer from src/viewer/index.html or a sibling viewer directory. The investigation confirmed the dist bundle checks multiple candidate paths, which matters when debugging viewer content that appears stale or missing after edits. The recorded MD5 can be used to track whether the source file changes across builds.

## Facts
- MD5 of src/viewer/index.html = b6218625c3dc725dc21f11a32c41036b
- dist/index.mjs resolves viewer index.html via three candidate paths relative to base: ../src/viewer/index.html, ../viewer/index.html, and viewer/index.html
- favicon.svg is resolved similarly with three candidate locations (../src/viewer/favicon.svg, ../viewer/favicon.svg, viewer/favicon.svg)
- Viewer config errors: AGENTMEMORY_VIEWER_HOST non-loopback requires AGENTMEMORY_SECRET; non-loopback bind requires VIEWER_ALLOWED_HOSTS with trusted Host header list; otherwise safe loopback bind
- Viewer routes: GET /, /viewer, and /agentmemory/viewer serve the viewer; otherwise responds "viewer not found"
- dist/index.mjs contains a viewerSkipped flag with reset logic, indicating fallback behavior when viewer assets are unavailable

## Concepts
- agentmemory viewer
- dist/index.mjs bundle
- static file path resolution
- viewer security config (AGENTMEMORY_VIEWER_HOST, AGENTMEMORY_SECRET, VIEWER_ALLOWED_HOSTS)
- bearer token auth for viewer

## Files
- `/Volumes/AI/agentmemory/src/viewer/index.html`
- `/Volumes/AI/agentmemory/dist/index.mjs`

_Importance: 4 · Confidence: 1_
