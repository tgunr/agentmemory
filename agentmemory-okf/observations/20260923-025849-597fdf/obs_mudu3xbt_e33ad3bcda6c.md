---
type: CommandRun
title: Inspected case-search HTML form fields and SortBy options
description: Python regex scan of /tmp/ody_us100.html for form parameters
resource: agentmemory://observation/obs_mudu3xbt_e33ad3bcda6c
tags: ["HTML form parameter extraction", "Python regex parsing", "sort dropdown options", "commandrun"]
timestamp: 2026-09-23T08:21:52.119393+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

The command scanned a saved HTML page from /tmp/ody_us100.html to identify searchable form fields and sorting options. This helps determine the expected request parameters for a case-search interface, though some fields had no value/checked matches and the sort list was cut off.

## Facts
- Command exited with code 0 and returned parsed HTML form parameter values.
- SearchBy and SortBy had no matches under the first generic value/checked regex; a separate select search found a SortBy dropdown with id selectSortBy.
- CaseStatusType returned values ['', '1', '2']; SearchType, SearchMode, NameTypeKy, BaseConnKy, StatusType, AllStatusTypes, and ShowInactive returned only empty/default values.
- Checkboxes chkCriminal, chkFamily, chkCivil, and chkProbate each returned an empty/default value.
- SortBy options visible in the output included casenumber, fileddate (selected), fileddaterev, and status; the snippet was truncated after status.

## Concepts
- HTML form parameter extraction
- Python regex parsing
- sort dropdown options

## Files
- `/tmp/ody_us100.html`

_Importance: 3 · Confidence: 1_
