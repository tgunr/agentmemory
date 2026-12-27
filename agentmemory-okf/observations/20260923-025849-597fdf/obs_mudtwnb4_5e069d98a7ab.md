---
type: CommandRun
title: Extracted case records from ody_res204.html
description: Python HTML-to-text parsing showed Record Count: 2
resource: agentmemory://observation/obs_mudtwnb4_5e069d98a7ab
tags: ["HTML table parsing", "Python regex text extraction", "court case records", "commandrun"]
timestamp: 2026-09-23T08:16:12.541332+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 2
confidence: 1
---
# Summary

A terminal command parsed an HTML court-records file and extracted text beginning at Record Count. It confirmed two case records with filing dates, courts, case types, and closed status. This establishes the available case entries in the source HTML for subsequent processing.

## Facts
- Command ran in /tmp with a Python3 heredoc reading /tmp/ody_res204.html as UTF-8 with errors ignored.
- The script removed HTML tags, unescaped entities, normalized pipe runs and whitespace, then found the substring Record Count and printed the next 1200 characters.
- Output reported Record Count: 2.
- Case 8602 is BRAD DOUCETTE VS. JAMES WEST, filed 02/16/1983, County Court at Law #1, All Other Civil Cases, Closed.
- Case 05-19183 is JAMES M COPE VS. JAMES H WEST, filed 04/20/2005, County Court at Law #2, Damages Motor Vehicle, Closed.
- Command exited with code 0 and no error.

## Concepts
- HTML table parsing
- Python regex text extraction
- court case records

## Files
- `/tmp/ody_res204.html`

_Importance: 2 · Confidence: 1_
