---
type: CommandRun
title: TDCJ inmate search returns multiple West James results
description: Curl POST to Texas TDCJ inmate search for lastName=West firstName=James gender=M
resource: agentmemory://observation/obs_mudtegn0_8593fd30d2d5
tags: ["HTTP POST form submission", "HTML response parsing with grep/tr", "TDCJ inmate search", "web scraping", "commandrun"]
timestamp: 2026-09-23T08:02:04.090091+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A curl POST request to the Texas Department of Criminal Justice inmate search portal returned HTTP 200 with 20136 bytes of HTML. The search for inmate last name West, first name James, gender M produced three matching records visible in the result table, each with a distinct SID linking to a detail page. The response was parsed using tr and grep to extract the matching inmate names and SID references.

## Facts
- HTTP 200 response, 20136 bytes saved to /tmp/tdcj_res2.html
- Search found 3 inmate records matching WEST, JAMES: sid=02962219 (WEST,JAMES), sid=50109098 (WEST,JAMES DYLIN), sid=06759227 (WEST,JAMES EDWARD)
- Query parameters: page=index, lastName=West, firstName=James, gender=M, race=ALL, btnSearch=Search
- Result links point to /InmateSearch/viewDetail.action with respective SIDs
- Cookies file /tmp/tdcj_cookies.txt was sent with the request

## Concepts
- HTTP POST form submission
- HTML response parsing with grep/tr
- TDCJ inmate search
- web scraping

## Files
- `/tmp/tdcj_res2.html`
- `/tmp/tdcj_cookies.txt`

_Importance: 5 · Confidence: 1_
