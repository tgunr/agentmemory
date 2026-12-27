---
type: CommandRun
title: TDCJ offender search returned HTTP 404
description: Terminal curl request to Texas offender database failed
resource: agentmemory://observation/obs_mudtbjhg_d7802a325b63
tags: ["HTTP web scraping", "curl POST request", "offender search API", "HTTP 404 error", "commandrun"]
timestamp: 2026-09-23T07:59:47.808189+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

The agent attempted to query the Texas Department of Criminal Justice offender search website using curl. The initial GET to retrieve the search form returned no parseable form elements, and the subsequent POST search request returned HTTP 404. The result page contained no matches for the searched name "West", indicating the search endpoints are currently inaccessible or have changed.

## Facts
- GET https://offender.tdcj.texas.gov/OffenderSearch/start.jsp returned no form/input/select HTML tags
- POST https://offender.tdcj.texas.gov/OffenderSearch/offenderSearchAction.do returned HTTP 404
- Search parameters: lastName=West&firstName=James&middleInitial=&gender=M&searchType=On
- Result file tdcj_result.html is 1012 bytes with 0 matches for "West"
- Command ran in /private/tmp with 120 second timeout

## Concepts
- HTTP web scraping
- curl POST request
- offender search API
- HTTP 404 error

## Files
- `/tmp/tdcj_form.html`
- `/tmp/tdcj_result.html`

_Importance: 5 · Confidence: 1_
