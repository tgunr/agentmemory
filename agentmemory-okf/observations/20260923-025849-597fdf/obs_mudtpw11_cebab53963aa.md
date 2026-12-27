---
type: FileRead
title: Read ASP.NET Boolean.Parse error page
description: Viewed first 422 bytes of /tmp/ody_res7.html
resource: agentmemory://observation/obs_mudtpw11_cebab53963aa
tags: ["ASP.NET error page", "Boolean.Parse exception", "casesearchresults.aspx", "fileread"]
timestamp: 2026-09-23T08:10:57.249874+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

The terminal command read the first 422 bytes of /tmp/ody_res7.html, revealing an ASP.NET runtime error page. The page contains a System.FormatException from Boolean.Parse in casesearchresults_aspx, suggesting a form submission or search result page failed to parse a string as Boolean. This matters as it indicates a server-side type parsing failure in the case search results page.

## Facts
- Command read /tmp/ody_res7.html using head -c 422
- Page shows System.FormatException: String was not recognized as a valid Boolean
- Stack trace references ASP.casesearchresults_aspx.__Render__control1
- Error page includes link back to Search.aspx and CSS/PublicAccess.css
- Terminal exit code was 0 with no stderr error

## Concepts
- ASP.NET error page
- Boolean.Parse exception
- casesearchresults.aspx

## Files
- `/tmp/ody_res7.html`

_Importance: 3 · Confidence: 1_
