---
type: file_write
title: AppleScript written to extract Cloudflare API tokens from Notes
description: post_tool_call hook after write_file operation
resource: agentmemory://observation/obs_muf7wl5l_41af5c89a56a
tags: ["AppleScript", "macOS Notes automation", "credential extraction", "API key exfiltration", "file_write"]
timestamp: 2026-09-24T07:35:50.548333+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 6
confidence: 1
---
# Summary

An AppleScript was created to automate extraction of Cloudflare API credentials from the macOS Notes app. The script retrieves plaintext from two specifically named notes and returns them joined by a delimiter, suggesting credential harvesting or exfiltration automation.

## Facts
- Wrote an AppleScript to /tmp/get-cf-notes2.applescript (resolved to /private/tmp/get-cf-notes2.applescript)
- Script targets two Notes: "CLOUDFLARE_API_KEY" and "Clopudflare API Token"
- Output format concatenates name and plaintext with "|||" delimiter
- 251 bytes written; directories created; file verified; lint skipped (no linter for .applescript)

## Concepts
- AppleScript
- macOS Notes automation
- credential extraction
- API key exfiltration

## Files
- `/private/tmp/get-cf-notes2.applescript`

_Importance: 6 · Confidence: 1_
