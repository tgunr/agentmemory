---
type: FileRead
title: Read error HTML from temporary file
description: head -c 250 of /tmp/ody_ures5.html shows ASP.NET SearchMode error
resource: agentmemory://observation/obs_mudwe0ax_834d2e1f493e
tags: ["ASP.NET WebForms error handling", "SearchMode validation", "casesearchresults.aspx", "fileread"]
timestamp: 2026-09-23T09:25:41.766227+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

A terminal command read the first 250 bytes of /tmp/ody_ures5.html, revealing an ASP.NET WebForms error page. The error indicates an invalid SearchMode exception originating from casesearchresults.aspx rendering. The page includes navigation back to Search.aspx and begins loading a stylesheet, suggesting a search results feature failure.

## Facts
- Command read first 250 bytes of /tmp/ody_ures5.html
- File contains ASP.NET error page with System.Exception: SearchMode is invalid.
- Stack trace references ASP.casesearchresults_aspx.__Render__control1
- Page includes Back link to Search.aspx and HTML stylesheet reference
- Exit code was 0 with no error

## Concepts
- ASP.NET WebForms error handling
- SearchMode validation
- casesearchresults.aspx

## Files
- `/tmp/ody_ures5.html`

_Importance: 3 · Confidence: 1_
