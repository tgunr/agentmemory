---
type: CommandRun
title: Fetched and parsed two Montgomery County TX court case detail pages
description: curl with cookie persistence and Python HTML-to-text extraction
resource: agentmemory://observation/obs_mudubozk_5a6997b3612f
tags: ["web scraping", "court records", "curl cookie session", "HTML parsing", "Texas criminal case data", "commandrun"]
timestamp: 2026-09-23T08:27:54.558377+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

Ran a terminal command that used curl with a persistent cookie and referer to download two Montgomery County, Texas Odyssey portal case detail pages, then ran a Python heredoc to convert the HTML to plain text and print case details. The extraction confirmed two felony cases for defendant James Andrew Riley: a 2025 state jail felony possession case that resulted in conviction and 45 days jail, and a 2026 third-degree felony possession case still pending with future hearings.

## Facts
- curl fetched CaseID=2823187 (HTTP 200, 20381 bytes) and CaseID=2883858 (HTTP 200, 14788 bytes) from odyssey.mctx.org/Unsecured/CaseDetail.aspx using cookie file ody_u2.txt
- Case 25-11-18370: State of Texas Vs. West, James Andrew Riley, Adult Felony, 359th Judicial District Court, filed 11/10/2025, charge POSS CS PG 1/1-B <1G (481.115(b), State Jail Felony), convicted and sentenced to 45 days county jail on 12/16/2025
- Case 26-06-10983: same defendant, Adult Felony, 435th Judicial District Court, filed 06/26/2026, charge POSS CS PG 1/1-B >=1G<4G (481.115(c), Third Degree Felony), pending with pre-trial conferences scheduled through 2027
- Python script stripped scripts/tags, unescaped HTML, and printed text segments starting at 'Case No.' from both /tmp/ody_case2.html and /tmp/ody_case3.html
- Defendant DOB 12/09/1992, SID TX50000467, attorney info and bond events extracted for both cases

## Concepts
- web scraping
- court records
- curl cookie session
- HTML parsing
- Texas criminal case data

## Files
- `/tmp/ody_case2.html`
- `/tmp/ody_case3.html`
- `/tmp/ody_u2.txt`

_Importance: 5 · Confidence: 1_
