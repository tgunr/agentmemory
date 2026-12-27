---
type: CommandRun
title: Extract hidden form parameters from HTML case search page
description: Python regex parsing of /tmp/ody_ures3.html select elements and hidden inputs
resource: agentmemory://observation/obs_mudwdnld_38bb5d557886
tags: ["HTML form parsing", "hidden form parameters", "web scraping", "commandrun"]
timestamp: 2026-09-23T09:25:25.294445+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A Python script was executed to extract form parameter values from /tmp/ody_ures3.html. It found CaseStatusType options (1, 2, and empty values) and SortBy options (casenumber, fileddate, fileddaterev, status), but could not locate SearchType, SearchMode, NameTypeKy, BaseConnKy, or StatusType as select elements or hidden inputs with values. This suggests these parameters may be set via JavaScript or are not present in the static HTML.

## Facts
- CaseStatusType select values: ['1', '2', '', '', '', '']
- SortBy select values: ['casenumber', 'fileddate', 'fileddaterev', 'status']
- SearchType, SearchMode, NameTypeKy, BaseConnKy, StatusType not found as select or hidden input with value
- Script used regex to parse name attributes and value attributes from HTML

## Concepts
- HTML form parsing
- hidden form parameters
- web scraping

## Files
- `/tmp/ody_ures3.html`

_Importance: 4 · Confidence: 1_
