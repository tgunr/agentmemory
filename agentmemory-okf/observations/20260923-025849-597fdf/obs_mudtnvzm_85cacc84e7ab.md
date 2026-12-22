---
type: CommandRun
title: Extracted court search JavaScript patterns from HTML
description: Searched /tmp/ody_s100b.html for SearchType/SearchMode/NameTypeKy/StatusType/ShowInactive JS context
resource: agentmemory://observation/obs_mudtnvzm_85cacc84e7ab
tags: ["JavaScript search form mode switching", "court case search UI", "DOM radio onclick handlers", "commandrun"]
timestamp: 2026-09-23T08:09:23.885693+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

Ran a Python snippet to locate JavaScript in /tmp/ody_s100b/html that sets SearchType/SearchMode before form submission. The HTML contains court case/party/attorney search mode radio buttons backed by Switch* functions, plus a SwitchCourtSearch function that toggles table rows via CSS feature detection. This reveals how the search UI switches between search modes client-side.

## Facts
- Command ran python3 on /tmp/ody_s100b.html with exit_code 0
- Found CaseSearchMode radios: CaseNumber (checked) with onclick SwitchCaseSearchMode(this.value, true)
- Found PartySearchMode radios: Name (PartyNameOption, checked) and BusinessName (PartyBusinessOption) with onclick SwitchPartyType(this.value, true)
- Found AttorneySearchMode radios: Name (AttorneyNameOption, checked) and BarNumber (AttorneyBarNumberOption) with onclick SwitchAttorneyType(this.value, true)
- Found function SwitchCourtSearch(SearchType, blnClear) using document.implementation CSS 2.0 feature detection for row display
- Segments also included helper setting oControl.style.display = sDisplayValue via getElementById

## Concepts
- JavaScript search form mode switching
- court case search UI
- DOM radio onclick handlers

## Files
- `/tmp/ody_s100b.html`

_Importance: 5 · Confidence: 1_
