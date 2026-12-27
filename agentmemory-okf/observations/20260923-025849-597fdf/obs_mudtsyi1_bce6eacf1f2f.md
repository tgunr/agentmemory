---
type: CommandRun
title: Extracted court records from ody_res13.html
description: Python script parsed HTML to extract "Record Count" segment with case details
resource: agentmemory://observation/obs_mudtsyi1_bce6eacf1f2f
tags: ["HTML parsing", "court records extraction", "criminal case data", "commandrun"]
timestamp: 2026-09-23T08:13:20.422744+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A Python one-liner parsed /tmp/ody_res13.html by removing scripts and tags, then printed the text segment beginning at "Record Count." The output reveals 14 criminal court cases involving defendants with the surname West/WEST across multiple county courts, with charges including DWI, theft, assault, evading arrest, disorderly conduct, criminal mischief, and drug paraphernalia possession.

## Facts
- Record Count: 14
- Script stripped scripts and HTML tags, unescaped entities, then located text after "Record Count"
- Cases span County Clerk and County Courts at Law #1 through #5
- Defendants include WEST, JAMES RUSSELL; WEST, JAMES RANDALL; WEST, JAMES CLEVELAND; WEST, JAMES RILEY; West, James Andrew; WEST, JAMES EARL; WEST, JAMES JASON; WEST, JAMES STEVEN; West, James
- Charges include DWI, DRIVING WHILE INTOXICATED, THEFT, ASSAULT CAUSES BODILY INJ, EVADING ARR/DETENTION, DISORDERLY CONDUCT, CRIM MISCHIEF, POSSESSION OF DRUG PARAPHERNALIA
- Statuses are Closed or Disposed; dates range from 01/01/1800 to 12/26/2025
- Case numbers range from 95-115069 to 25-399988

## Concepts
- HTML parsing
- court records extraction
- criminal case data

## Files
- `/tmp/ody_res13.html`

_Importance: 4 · Confidence: 1_
