---
type: CommandRun
title: Fetch and parse Odyssey court case detail page
description: curl retrieved CaseID 2724956 from odyssey.mctx.org, Python stripped HTML for text extraction
resource: agentmemory://observation/obs_mudwcfxj_81b039057f8b
tags: ["web scraping", "HTML parsing", "curl", "Odyssey Public Access", "court records", "commandrun"]
timestamp: 2026-09-23T09:24:28.706041+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

The agent fetched a case detail page from the Odyssey Public Access court records system using curl with a custom user agent and cookie persistence, then used Python to strip HTML tags and extract text content around "Case Details". The request succeeded (HTTP 200, 7169 bytes), but the extracted text appears to contain mostly navigation, footer, and JavaScript boilerplate rather than substantive case details.

## Facts
- Command ran curl with custom UA, cookie file ody_u2.txt, referer header, saving to /tmp/ody_cd2724956.html
- Target URL: https://odyssey.mctx.org/Unsecured/CaseDetail.aspx?CaseID=2724956
- HTTP response: 200, 7169 bytes downloaded
- Python parsed HTML by stripping tags, unescaping entities, collapsing whitespace, and printing text near "Case Details"
- Extracted text shows Tyler Technologies Odyssey Public Access navigation (District Clerk Court Records, All Courts, Criminal Records, Civil & Family Case Records) and JS boilerplate; substantive case data not clearly visible in truncated output
- Files involved: /tmp/ody_cd2724956.html, /tmp/ody_u2.txt

## Concepts
- web scraping
- HTML parsing
- curl
- Odyssey Public Access
- court records

## Files
- `/tmp/ody_cd2724956.html`
- `/tmp/ody_u2.txt`

_Importance: 4 · Confidence: 1_
