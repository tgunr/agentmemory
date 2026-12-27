---
type: CommandRun
title: Extracted unique form field names from ODY search page
description: /tmp/ody_s100b.html via grep
resource: agentmemory://observation/obs_mudtolju_54f5d94b9f6b
tags: ["ODY search page", "HTML form fields", "grep extraction", "commandrun"]
timestamp: 2026-09-23T08:09:57.015799+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 0.9
---
# Summary

The grep scanned the saved ODY search HTML and listed unique form control names, exposing the available query and control parameters for that search page.

## Facts
- Command searched /tmp/ody_s100b.html for name attributes, sorted unique matches, and returned the first 40.
- Form field names include: AllStatusTypes, BaseConnKy, CaseCategories, CaseSearchValue, CaseStatusType, CaseTypeIDs, chkCivil, chkCivilMagist, chkCriminal, chkCriminalMagist, chkDtRangeCivil, chkDtRangeCriminal, chkDtRangeFamily, chkDtRangeProbate, chkFamily, chkFamilyMagist, chkProbate, chkProbateMagist, CitationSearchValue, ClearSearch, CourtCaseSearchValue, DateOfBirth, DriverLicNum, FirstName, HearingTypeIDs, LastName, MainContent, MiddleName, NameTypeKy, NodeDesc, NodeID, RequireFirstName, SearchMode, SearchParameters, SearchParams, SearchSubmit, SearchType, ShowInactive, SortBy, StatusType.

## Concepts
- ODY search page
- HTML form fields
- grep extraction

## Files
- `/tmp/ody_s100b.html`

_Importance: 3 · Confidence: 0.9_
