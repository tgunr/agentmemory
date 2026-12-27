---
type: FileRead
title: Read codebase index from intel_map.txt
description: Tool read_file on /tmp/intel_map.txt
resource: agentmemory://observation/obs_muq3v8zj_e4c41a08dc73
tags: ["FastAPI route index", "codebase map", "SSE queue handler", "taxonomy and tag management API", "fileread"]
timestamp: 2026-10-01T22:28:17.597429+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 4
confidence: 1
---
# Summary

The agent read /tmp/intel_map.txt, which contains a structured index of a Python FastAPI application. The file documents class definitions, HTTP route handlers, middleware, utility functions, and signature declarations for taxonomy/feedback tagging logic. This appears to be a code map used for navigation or context gathering in an image tagging/server application.

## Facts
- File path: /tmp/intel_map.txt
- Total lines: 66, file size: 3432 bytes
- Index maps a Python/FastAPI application with classes, routes, and helper functions
- Classes listed: JobCancelledError (line 50), SSEQueueHandler (line 165)
- HTTP routes include: /, /api/browse, /api/images, /api/image, /api/taxonomy, /api/tags, /api/models, /api/system, /api/status, /api/stop, /health, /api/tag, /api/stream, /api/logs/download
- Signature functions listed: make_derived_tag, merge_tags, build_feedback_artifact, apply_feedback_at_scan, make_user_tag, make_override, validate_axis_key, validate_value_key, taxonomy_summary
- Tag management endpoints exist for user tags, overrides, deletion, and reset-deletion via PUT/POST methods

## Concepts
- FastAPI route index
- codebase map
- SSE queue handler
- taxonomy and tag management API

## Files
- `/tmp/intel_map.txt`

_Importance: 4 · Confidence: 1_
