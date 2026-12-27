---
type: CommandRun
title: Party-by-name search field mapping extracted from HTML
description: Parsed /tmp/ody_s100b.html for SearchBy == 1 JavaScript logic
resource: agentmemory://observation/obs_mudtpoel_2acacd3cc37f
tags: ["JavaScript switch case form field mapping", "SearchBy parameter handling", "NameTypeKy DBA ALIAS mapping", "commandrun"]
timestamp: 2026-09-23T08:10:47.369647+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A Python script searched /tmp/ody_s100b.html for the JavaScript handling SearchBy == 1 on the PARTY tab. It extracted a switch statement revealing how NameTypeKy, BaseConnKy, and SearchType are populated for party-by-name searches, including a defect comment ODY-148826 indicating BaseConnKy "DF" routes to Defendant search.

## Facts
- case "1" sets SearchType = "PARTY"
- NameTypeKy = "DBA" when SearchMode == "BUSINESSNAME", otherwise "ALIAS"
- BaseConnKy = "DF" with comment "// ODY-148826 to use search by Defendant"
- case "2" sets SearchType = "PARTY", NameTypeKy = "ALIAS", BaseConnKy = "AT"
- case "3" uses JUDOFFC with CaseCategories from CR/CV/FAM/PR checkboxes
- case "4" uses MAGIST with similar case category checkboxes
- case "5" begins DATE calendar logic under condition "CASE" == "CALENDAR"

## Concepts
- JavaScript switch case form field mapping
- SearchBy parameter handling
- NameTypeKy DBA ALIAS mapping

## Files
- `/tmp/ody_s100b.html`

_Importance: 5 · Confidence: 1_
