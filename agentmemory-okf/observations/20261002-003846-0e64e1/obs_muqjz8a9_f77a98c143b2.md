---
type: CommandRun
title: Inspected make_user_tag and feedback application logic
description: imgtagplus-fork tags.py and app.py
resource: agentmemory://observation/obs_muqjz8a9_f77a98c143b2
tags: ["user tag validation", "feedback application at scan", "XMP sidecar persistence", "commandrun"]
timestamp: 2026-10-02T05:59:17.166482+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 5
confidence: 1
---
# Summary

Ran grep and sed to inspect imgtagplus/tags.py and imgtagplus/app.py in the imgtagplus-fork repository. The output shows the make_user_tag constructor contract and the scan-time feedback application loop that merges user-confirmed and user-override records into sidecar user_tags/user_overrides. This matters because it defines how human assertions are validated and persisted without aborting scans on write failures.

## Facts
- make_user_tag(axis: str, key: str, *, confirmed_by: str = "user", set_at_utc: str | None = None) -> dict[str, Any] defined at tags.py:326
- User tags carry confirmed_by and set_at_utc but must NOT carry confidence; human assertions forbid confidence assignment
- app.py applies sidecar feedback via apply_feedback_at_scan, restamping user_confirmed records into user_tags and popping matching overrides
- user_override feedback creates overrides via make_override with old and new keys
- Feedback persistence failures never abort a scan; the XMP sidecar is the primary artifact

## Concepts
- user tag validation
- feedback application at scan
- XMP sidecar persistence

## Files
- `imgtagplus/tags.py`
- `imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
