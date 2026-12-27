---
type: FileRead
title: Read scan-time stamping bug fix summary for _refresh_scan_feedback
description: imgtagplus/app.py provenance fix payload
resource: agentmemory://observation/obs_muql7xxg_56570d8b89ef
tags: ["provenance tracking", "scan-time stamping bug", "user_tags promotion", "confirmed_by metadata", "fileread"]
timestamp: 2026-10-02T06:34:03.265561+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 6
confidence: 1
---
# Summary

A payload file summarizing a fix to a scan-time stamping bug in imgtagplus/app.py's _refresh_scan_feedback function. The bug caused every resolved axis to be restamped as confirmed_by:unvetted, corrupting provenance. The fix restores correct provenance tracking, prevents derived axes from being promoted to user_tags, and purges stale unvetted leftovers.

## Facts
- File read: /tmp/t9d07_payload.json (437 bytes, 1 line)
- Fix location: _refresh_scan_feedback in imgtagplus/app.py
- Root cause: scan-time stamper restamped every resolved axis as confirmed_by:unvetted
- Human records now re-asserted from true provenance: user_confirmed → confirmed_by:user; user_override → override record
- Pure derived axes are no longer promoted into user_tags
- Stale unvetted leftovers from the pre-fix stamper are purged

## Concepts
- provenance tracking
- scan-time stamping bug
- user_tags promotion
- confirmed_by metadata

## Files
- `imgtagplus/app.py`
- `/tmp/t9d07_payload.json`

_Importance: 6 · Confidence: 1_
