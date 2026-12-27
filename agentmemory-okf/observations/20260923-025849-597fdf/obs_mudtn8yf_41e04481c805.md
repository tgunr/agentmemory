---
type: CommandRun
title: Extracted HTML element IDs and form action from ody_s100b.html
description: Inspected court case search HTML form structure in /tmp
resource: agentmemory://observation/obs_mudtn8yf_41e04481c805
tags: ["HTML form inspection", "DOM element ID extraction", "court case search form", "ASP.NET postback", "commandrun"]
timestamp: 2026-09-23T08:08:54.036340+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

Ran grep commands on /tmp/ody_s100b.html to enumerate unique element IDs and identify the form action. The page contains a POST search form targeting Search.aspx?ID=100 with fields for person name, birth date, driver license, court/citation search, and date ranges. This reveals the structure of a court case search interface likely used for subsequent interaction or automation.

## Facts
- Command ran against /tmp/ody_s100b.html
- Extracted 44 unique element IDs spanning lines 25-80 of sorted output
- Form element found: name="SearchParameters", method="post", action="Search.aspx?ID=100"
- Search input fields include FirstName, LastName, MiddleName, DateOfBirth, DriverLicNum
- Search-related IDs: SearchParameters, SearchSubmit, SearchParams, SearchMode, SearchType
- Checkboxes present: chkFamilyMagist, chkProbate, chkProbateMagist; options: OpenOption, ClosedOption, ShowInactive
- Date range fields: DateFiledOnAfter/Before, DateSettingOnAfter/Before
- Court and citation search sections: CourtCaseSearchHeader/Value, CitationSearchHeader/Value
- Exit code 0, no errors

## Concepts
- HTML form inspection
- DOM element ID extraction
- court case search form
- ASP.NET postback

## Files
- `/tmp/ody_s100b.html`

_Importance: 4 · Confidence: 1_
