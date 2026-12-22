---
type: CommandRun
title: Investigated SwitchCourtSearch and SearchMode patterns in HTML file
description: grep analysis of /tmp/ody_s100b.html
resource: agentmemory://observation/obs_mudtoabb_51ee8c5fe1ad
tags: ["grep text search", "HTML JavaScript integration", "SearchMode switching", "court search interface", "commandrun"]
timestamp: 2026-09-23T08:09:42.451987+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

The terminal was used to search /tmp/ody_s100b.html for SwitchCourtSearch occurrences and SearchMode usage patterns. The investigation revealed 2 SwitchCourtSearch references and extensive SearchMode integration across JavaScript functions and HTML event handlers for switching between attorney, case, and party search modes.

## Facts
- File /tmp/ody_s100b.html contains exactly 2 occurrences of 'SwitchCourtSearch'
- SearchMode appears in JavaScript toString() calls, onclick HTML attributes for SwitchAttorneyType, SwitchCaseSearchMode, and SwitchPartyType, as an input name attribute, and in document.getElementById() references
- All three grep commands completed successfully with exit code 0 within the 30 second timeout

## Concepts
- grep text search
- HTML JavaScript integration
- SearchMode switching
- court search interface

## Files
- `/tmp/ody_s100b.html`

_Importance: 3 · Confidence: 1_
