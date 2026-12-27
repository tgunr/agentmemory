---
type: CommandRun
title: Parsed Odyssey public access HTML response
description: Command extracted text from /tmp/ody_res200.html
resource: agentmemory://observation/obs_mudtu6ne_1207193d183c
tags: ["Odyssey public access", "HTML parsing", "error response", "commandrun"]
timestamp: 2026-09-23T08:14:17.638986+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

The command attempted to locate record-count data in the saved Odyssey response, but the response is an error page rather than a results page. This indicates the HTTP response likely did not successfully return searchable records, so the saved HTML cannot be used as record data.

## Facts
- Command ran Python against /tmp/ody_res200.html with HTML tags stripped and whitespace normalized
- The extracted text did not contain "Record Count"; instead it contained "Public Access Error"
- The page states "An error occurred while processing your request. Please contact your system administrator."
- Configuration details shown include SiteID "Configured (PROD2023)", Mode "ISAPI", Location "ODY2023PROD", and transport "http://ody23webapp.montgomery.county.local"

## Concepts
- Odyssey public access
- HTML parsing
- error response

## Files
- `/tmp/ody_res200.html`

_Importance: 3 · Confidence: 1_
