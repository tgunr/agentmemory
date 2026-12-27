---
type: CommandRun
title: TDCJ SID search returned generic inmate search page
description: Attempted a TDCJ inmate lookup for SID TX07458251 via curl and saved the response HTML.
resource: agentmemory://observation/obs_muduhv3r_f8bb0e30c648
tags: ["TDCJ inmate search", "curl cookie-based HTTP session", "HTML form parsing", "Texas inmate database lookup", "commandrun"]
timestamp: 2026-09-23T08:32:42.421521+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

A curl-based lookup was attempted against the Texas Department of Criminal Justice inmate search for a specific SID. The response was a generic search page rather than an inmate result, so the query may not have submitted or completed successfully.

## Facts
- Ran in /tmp using curl with User-Agent Mozilla/5.0 Chrome/126 and a cookie jar at /tmp/tdcj_cookies.txt.
- Requested the TDCJ InmateSearch start page, then posted a search with page=index, sid=TX07458251, gender=M, race=ALL, and btnSearch=Search while leaving lastName, firstName, and tdcj blank.
- The search endpoint returned HTTP 200 and 15317 bytes, saved as /tmp/tdcj_sid.html.
- Parsed HTML text showed the TDCJ Inmate Search page and the hint “Please specify one or more of the following fields,” plus “SID number must be 8 digits. Use zeros at the beginning if necessary.”
- The extraction printed the first 600 characters because “lastname” was not found in the text; the visible content was the generic search form/hints rather than a matched inmate record.

## Concepts
- TDCJ inmate search
- curl cookie-based HTTP session
- HTML form parsing
- Texas inmate database lookup

## Files
- `/tmp/tdcj_sid.html`
- `/tmp/tdcj_cookies.txt`

_Importance: 3 · Confidence: 1_
