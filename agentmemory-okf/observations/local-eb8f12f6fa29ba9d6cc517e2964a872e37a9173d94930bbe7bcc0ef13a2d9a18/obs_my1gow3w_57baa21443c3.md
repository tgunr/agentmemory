---
type: file_edit
title: Relax session-id cookie assertion to allow leading digit prefix
description: Patch applied to /tmp/amazon_seed_session.py after a post-tool-call validation
resource: agentmemory://observation/obs_my1gow3w_57baa21443c3
tags: ["Python assertion-based sanity check", "HTTP cookie validation (session-id, at-main)", "session seeding script", "string startswith vs isdigit validation", "file_edit"]
timestamp: 2026-12-24T11:11:50.924242+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

A validation tweak was applied to the Amazon session seeding script so the session-id cookie check accepts values starting with "1" rather than requiring all digits. This prevents the sanity assertion from breaking when the cookie contains non-digit characters, while still verifying the cookie exists. The patch applied cleanly with a clean lint result.

## Facts
- Patch tool modified /tmp/amazon_seed_session.py successfully (status ok, lint ok, duration 763ms)
- Changed assertion from names["session-id"].isdigit() to names["session-id"].startswith("1") for the "session-id" cookie
- Reason: session-id cookie value was not purely digits, so the strict isdigit check would fail the sanity check
- Existing adjacent assertions retained: "session-id" in names, "at-main" in names with length greater than 100, and print of sanity ok with cookie count
- Script context: sanity check of decrypted cookie values appearing as real cookies, keyed by cookie name

## Concepts
- Python assertion-based sanity check
- HTTP cookie validation (session-id, at-main)
- session seeding script
- string startswith vs isdigit validation

## Files
- `/tmp/amazon_seed_session.py`

_Importance: 3 · Confidence: 1_
