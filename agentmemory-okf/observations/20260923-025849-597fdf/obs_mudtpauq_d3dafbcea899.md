---
type: discovery
title: Extracted NameTypeKy and SearchBy form mappings from HTML
description: Parsed /tmp/ody_s100b.html for SwitchCourtSearch JavaScript assignments
resource: agentmemory://observation/obs_mudtpauq_d3dafbcea899
tags: ["HTML form reverse engineering", "JavaScript form field switching", "court search UI", "discovery"]
timestamp: 2026-09-23T08:10:29.806796+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A Python script parsed /tmp/ody_s100b.html to extract NameTypeKy and SearchBy field definitions, revealing how the SwitchCourtSearch function maps search modes (Case, Party, etc.) to hidden form field values in the ODYSSEY court search interface.

## Facts
- NameTypeKy is a hidden input initialized with empty value, set via JS to "", "DBA", or "ALIAS" depending on search mode
- SearchType values observed: CASE, PARTY, JUDOFFC
- BaseConnKy values observed: "", "DF", "AT" with comment // ODY-148826
- SearchBy radio options: Case (0), Party/Defendant (1), Citation (5), Attorney (2), DateFiled (6)

## Concepts
- HTML form reverse engineering
- JavaScript form field switching
- court search UI

## Files
- `/tmp/ody_s100b.html`

_Importance: 4 · Confidence: 1_
