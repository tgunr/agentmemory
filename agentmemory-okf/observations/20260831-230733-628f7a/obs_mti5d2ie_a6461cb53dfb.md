---
type: FileRead
title: Read Claude export manifest JSON with download URLs
description: Manifest at /Users/davec/Downloads/manifest-abff1189-...json
resource: agentmemory://observation/obs_mti5d2ie_a6461cb53dfb
tags: ["Claude data export manifest", "one-time-use export URLs", "manifest JSON", "fileread"]
timestamp: 2026-09-01T04:08:16.880824+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 2
confidence: 1
---
# Summary

Read a JSON manifest listing three export batches (light metadata, projects, conversations) with single-use download URLs. This manifest is the entry point for downloading a Claude data export, where each category URL must be fetched exactly once before it expires.

## Facts
- Manifest contains 3 data files with one-time-use export URLs: light_metadata-000.zip, projects-000.zip, conversations-000.zip
- Created at 2026-09-01T04:03:43.070685+00:00, version 1.0, total_lines 28, file_size 989 bytes
- Each export URL can only be used once; files are hosted under claude.ai/export/abff1189-619a-44e1-85dc-40353df7068f/download/

## Concepts
- Claude data export manifest
- one-time-use export URLs
- manifest JSON

## Files
- `/Users/davec/Downloads/manifest-abff1189-619a-44e1-85dc-40353df7068f-1788235400-452d0ff2-2026-09-01-04-03-43.json`

_Importance: 2 · Confidence: 1_
