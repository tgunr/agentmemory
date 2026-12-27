---
type: CommandRun
title: Extracted SwitchPartyType JavaScript from HTML
description: Ran python3 to extract function SwitchPartyType from /tmp/ody_s100b.html
resource: agentmemory://observation/obs_mudtot6v_699d57838e8f
tags: ["JavaScript DOM manipulation", "Party search type switching", "Form field visibility control", "commandrun"]
timestamp: 2026-09-23T08:10:06.916813+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A terminal command used python3 to read /tmp/ody_s100b.html and print the SwitchPartyType JavaScript function. The function controls which search form fields are displayed based on PartyType, with the "Name" case showing name input fields and hiding business/state/bar-related fields. This reveals the frontend party search mode switching logic.

## Facts
- Command extracted first 1500 chars of function SwitchPartyType(PartyType, blnClear) from /tmp/ody_s100b.html
- Function uses document.implementation.hasFeature("CSS","2.0") to set RowDisplayType and DisplayType
- Case "Name" shows LastName/FirstName/MiddleName fields and hides BusinessDiv, OtherAgencyDiv, BarNumberDiv, StateIDDiv, StateDiv
- Exit code 0, output captured successfully

## Concepts
- JavaScript DOM manipulation
- Party search type switching
- Form field visibility control

## Files
- `/tmp/ody_s100b.html`

_Importance: 5 · Confidence: 1_
