---
type: CommandRun
title: Extracted ValidateSearchParameters JavaScript from HTML form
description: Ran python3 to read /tmp/ody_ures6.html and print the ValidateSearchParameters function
resource: agentmemory://observation/obs_mudwef8z_264bb37a482e
tags: ["JavaScript form validation", "search parameter mapping", "POST request building", "commandrun"]
timestamp: 2026-09-23T09:26:01.133803+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A Python script extracted the ValidateSearchParameters function from an HTML file, revealing how a web form builds its search parameters client-side before submission. The JavaScript maps different SearchBy modes (0-3) to specific SearchType, NameTypeKy, and BaseConnKy hidden field values, with case "1" using BaseConnKy="DF" for Defendant search per ticket ODY-148826. This is relevant to understanding how successful search requests (like the COUNTY success at res13) construct their POST payloads.

## Facts
- Command searched for 'function ValidateSearchParameters' in /tmp/ody_ures6.html and printed ~1500 characters of JavaScript
- The function calls CheckSearchParameters() first, then branches on GetSearchBy() value
- SearchBy case "0" sets SearchType="CASE", NameTypeKy="", BaseConnKy=""
- SearchBy case "1" sets SearchType="PARTY", NameTypeKy="DBA" for BUSINESSNAME mode or "ALIAS" otherwise, BaseConnKy="DF" (comment: ODY-148826 to use search by Defendant)
- SearchBy case "2" sets SearchType="PARTY", NameTypeKy="ALIAS", BaseConnKy="AT"
- SearchBy case "3" sets SearchType="JUDOFFC", NameTypeKy="", BaseConnKy=""

## Concepts
- JavaScript form validation
- search parameter mapping
- POST request building

## Files
- `/tmp/ody_ures6.html`

_Importance: 5 · Confidence: 1_
