---
type: FileRead
title: Read server.py (lines 358-385)
description: Inspecting image tag state management and view logic
resource: agentmemory://observation/obs_muqhot87_acb0f1fd897a
tags: ["file locking", "sidecar files", "metadata merging", "FastAPI", "fileread"]
timestamp: 2026-10-02T04:55:11.861539+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 4
confidence: 1
---
# Summary

The agent is examining the backend server logic for handling image metadata. It has identified how tag states are persisted under locks and how the merged view is constructed for the client.

## Facts
- _save_tag_state uses a per-image lock via _get_image_lock to prevent race conditions during sidecar writes.
- The sidecar data includes derived_tags, user_tags, user_deletions, user_overrides, and feedback.
- _tag_view provides a merged effective-tag view, including file_hash and sidecar_path.
- The file contains API endpoints, starting with /api/taxonomy at line 385.

## Concepts
- file locking
- sidecar files
- metadata merging
- FastAPI

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
