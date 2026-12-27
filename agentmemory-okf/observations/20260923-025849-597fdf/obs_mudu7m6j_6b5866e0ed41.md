---
type: CommandRun
title: Fetched and parsed Montgomery County TX Odyssey court case detail
description: curl retrieved CaseID 2724956; Python stripped HTML and printed cleaned text
resource: agentmemory://observation/obs_mudu7m6j_6b5866e0ed41
tags: ["web scraping", "curl", "court records", "Odyssey portal", "HTML parsing", "Texas criminal case", "commandrun"]
timestamp: 2026-09-23T08:24:44.297937+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A terminal command fetched a Montgomery County, Texas Odyssey portal case detail page via curl with session cookies and a referer header, then used an inline Python script to strip scripts and HTML tags and print the cleaned text. The extracted record shows defendant WEST, JAMES EDWARD, Jr. was convicted of a state jail felony drug possession charge and sentenced to 90 days in county jail.

## Facts
- Command ran in /tmp with curl using UA, cookies (ody_u2.txt), and referer to odyssey.mctx.org
- HTTP response: CASE 200 30380; saved HTML to /tmp/ody_case.html
- Case No. 24-10-15683; State of Texas Vs. WEST, JAMES EDWARD, Jr.; Adult Felony filed by Information
- Charge: POSS CS PG 1/1-B <1G, statute 481.115(b), State Jail Felony, offense date 10/06/2024
- Plea Guilty and Disposition Convicted on 11/12/2025 before Judicial Officer Michalk, Lisa
- Sentenced to 90 days in Montgomery County Sheriff's Office Jail with 90 days jail credit
- Total financial assessment $380.00, payments $0.00, balance due $380.00 as of 09/23/2026
- Python cleaned HTML by removing scripts, stripping tags, unescaping entities, and collapsing whitespace/pipes

## Concepts
- web scraping
- curl
- court records
- Odyssey portal
- HTML parsing
- Texas criminal case

## Files
- `/tmp/ody_case.html`
- `/tmp/ody_u2.txt`

_Importance: 5 · Confidence: 1_
