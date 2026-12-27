---
type: CommandRun
title: Extracted court record data from HTML via Python
description: Parsed /tmp/ody_res13.html to retrieve 14 criminal case records
resource: agentmemory://observation/obs_mudu1e35_de488580e84f
tags: ["HTML parsing", "court records extraction", "データ抽出", "commandrun"]
timestamp: 2026-09-23T08:19:53.842972+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A Python script was executed in the terminal to parse /tmp/ody_res13.html, extracting criminal court case data. The script removed HTML markup, unescaped entities, normalized whitespace, and output 6000 characters beginning at "Record Count". The result shows 14 case records with defendant names, dates of birth, filing dates, courts, case types, statuses, and charges, spanning dates from 01/01/1800 to 12/26/2025.

## Facts
- Record Count: 14 cases extracted from /tmp/ody_res13.html
- Cases span case numbers including 43831, 43832, 20735, 20785, 95-115069, 98-139451, 01-164273, 08-237141, 08-237142, 11-271729, 12-275515, 13-290475, 17-321801, 25-399988
- Defendants include various name variants: WEST, JAMES RUSSELL; West, James; WEST, JAMES STEVEN; WEST, JAMES RANDALL; WEST, JAMES CLEVELAND; WEST, JAMES RILEY; West, James Andrew; WEST, JAMES EARL; WEST, JAMES JASON
- Case types include Criminal Other/Unknown and Criminal Misdemeanor; statuses include Closed and Disposed
- Python script stripped HTML tags, unescaped HTML entities, normalized whitespace, then printed the section starting at "Record Count"

## Concepts
- HTML parsing
- court records extraction
- データ抽出

## Files
- `/tmp/ody_res13.html`

_Importance: 5 · Confidence: 1_
