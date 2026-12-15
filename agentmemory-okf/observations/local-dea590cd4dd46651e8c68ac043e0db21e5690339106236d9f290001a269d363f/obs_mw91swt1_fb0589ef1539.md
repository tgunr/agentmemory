---
type: Error
title: File write blocked: stale content
description: Attempted to overwrite /tmp/va_doc.html without reading first
resource: agentmemory://observation/obs_mw91swt1_fb0589ef1539
tags: ["stale write protection", "file integrity", "error"]
timestamp: 2026-11-09T09:17:48.945864+00:00
source: agentmemory
session_id: local-dea590cd4dd46651e8c68ac043e0db21e5690339106236d9f290001a269d363f
importance: 5
confidence: 1
---
# Summary

The agent attempted to write a new HTML document to /tmp/va_doc.html, but the operation was blocked by a safety mechanism. This mechanism prevents accidental data loss when an agent tries to overwrite a file it hasn't fully read first.

## Facts
- The tool `write_file` was rejected because the current contents of `/tmp/va_doc.html` have not been read by the agent in this session.
- The system prevents overwriting files when the agent's knowledge of the file is potentially stale or incomplete.
- The error message recommends using `read_file` followed by a merge or using `patch` for targeted edits.

## Concepts
- stale write protection
- file integrity

## Files
- `/tmp/va_doc.html`

_Importance: 5 · Confidence: 1_
