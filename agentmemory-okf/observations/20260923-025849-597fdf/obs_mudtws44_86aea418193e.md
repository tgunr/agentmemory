---
type: CommandRun
title: Odyssey District party search hit Public Access Error
description: POST to Odyssey Search.aspx ID=200 with criminal-only party filters
resource: agentmemory://observation/obs_mudtws44_86aea418193e
tags: ["Odyssey court records search", "party name search", "criminal case filter", "HTTP POST form submission", "ViewState and EventValidation", "Public Access Error", "commandrun"]
timestamp: 2026-09-23T08:16:18.769971+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

The command attempted an Odyssey County court search for James West under District court NodeID=200 using a criminal-only party query. The server returned a generic public access error instead of case records or a usable record count. This means the search attempt failed before returning usable data.

## Facts
- Request returned HTTP 200 and downloaded 2843 bytes to /tmp/ody_res205.html.
- Response contained "Public Access Error" and "An error occurred while processing your request."
- No "System.Exception" text was found in the response.
- Search targeted District court NodeID=200 for party name James West with only chkCriminal enabled and other case-type checkboxes false.
- The request used form fields SearchType=PARTY, SearchMode=NAME, and StatusType/AllStatusTypes enabled.

## Concepts
- Odyssey court records search
- party name search
- criminal case filter
- HTTP POST form submission
- ViewState and EventValidation
- Public Access Error

## Files
- `/tmp/ody_res205.html`

_Importance: 4 · Confidence: 1_
