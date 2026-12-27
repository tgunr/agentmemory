---
type: CommandRun
title: Court records search POST to Odyssey portal via curl
description: Terminal command searching party "West, James" on odyssey.mctx.org
resource: agentmemory://observation/obs_mudwd2jy_4a42d9e08322
tags: ["cURL HTTP POST", "ASP.NET ViewState and EventValidation", "cookie jar session persistence", "court records scraping", "Odyssey public access portal", "commandrun"]
timestamp: 2026-09-23T09:24:58.027086+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A terminal command used cURL to submit a party search against the Odyssey public access court portal, reusing captured ViewState and EventValidation tokens and a cookie jar for session continuity. The search targeted "West, James" across all courts and returned a 158KB HTML results page, indicating successful data retrieval for likely court records scraping or automation.

## Facts
- Executed curl POST to https://odyssey.mctx.org/Unsecured/Search.aspx?ID=100 with ASP.NET ViewState/EventValidation tokens loaded from /tmp/us_vs.txt and /tmp/us_ev.txt
- Search parameters: NodeDesc=All Courts, LastName=West, FirstName=James, ExactName=on, SearchType=PARTY, SortBy=FileDate, plus a long NodeID list of court nodes
- Cookie persistence via cookie jar /tmp/ody_u2.txt (-b and -c flags); user agent set to Chrome/126
- Response: HTTP 200, 158190 bytes downloaded; HTML saved to /tmp/ody_ures3.html
- Command completed with exit_code 0, no error; timeout set to 150 seconds

## Concepts
- cURL HTTP POST
- ASP.NET ViewState and EventValidation
- cookie jar session persistence
- court records scraping
- Odyssey public access portal

## Files
- `/tmp/us_vs.txt`
- `/tmp/us_ev.txt`
- `/tmp/ody_u2.txt`
- `/tmp/ody_ures3.html`

_Importance: 5 · Confidence: 1_
