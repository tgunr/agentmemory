---
type: CommandRun
title: Extracted ASP.NET view state fields from HTML form
description: Ran Python regex script against /tmp/ody_ures3.html to parse __VIEWSTATE, __EVENTVALIDATION, __VIEWSTATEGENERATOR and form field names
resource: agentmemory://observation/obs_mudwdid0_a02d1ac6ce3e
tags: ["ASP.NET WebForms view state", "HTML form parsing with regex", "court case search form automation", "commandrun"]
timestamp: 2026-09-23T09:25:18.511338+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A Python script used regular expressions to extract ASP.NET WebForms hidden field values (__VIEWSTATE, __EVENTVALIDATION, __VIEWSTATEGENERATOR) from a saved HTML page at /tmp/ody_ures3.html. It also enumerated all form input/select names, revealing a court case search form with fields for party names, dates of birth, driver license numbers, citation/court case values, and case type checkboxes. The extracted view state values were persisted to text files for potential reuse in automated form submission.

## Facts
- __VIEWSTATE length: 164 characters
- __EVENTVALIDATION length: 48 characters
- __VIEWSTATEGENERATOR value: 08B92D09
- Extracted values written to /tmp/ur_vs.txt and /tmp/ur_ev.txt
- Form field names include CaseStatusType, SearchParameters, CaseSearchValue, CitationSearchValue, CourtCaseSearchValue, LastName, FirstName, MiddleName, DateOfBirth, DriverLicNum, SortBy, SearchSubmit, ClearSearch, and various checkbox fields for case types and date ranges
- Command exit code: 0, no errors

## Concepts
- ASP.NET WebForms view state
- HTML form parsing with regex
- court case search form automation

## Files
- `/tmp/ody_ures3.html`
- `/tmp/ur_vs.txt`
- `/tmp/ur_ev.txt`

_Importance: 5 · Confidence: 1_
