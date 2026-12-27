---
type: CommandRun
title: Inspected SwitchPartyType function in ody_s100b.html
description: Searched for SearchMode usage within a 4000-char segment after function SwitchPartyType
resource: agentmemory://observation/obs_mudtoy7k_e882ac3ef8b1
tags: ["JavaScript DOM manipulation", "document.getElementById", "party type search mode switching", "HTML form field control", "commandrun"]
timestamp: 2026-09-23T08:10:13.421166+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

A Python script searched the HTML file for the SwitchPartyType function and scanned for SearchMode references within its body. It found a single assignment setting the SearchMode element value to "NAME", along with adjacent UI label and conditional display logic. This reveals how the page switches search modes, likely for a legal/court record lookup interface.

## Facts
- File read: /tmp/ody_s100b.html (UTF-8, errors ignored)
- Located JavaScript function SwitchPartyType; extracted 4000 chars following it
- Found one occurrence of SearchMode: document.getElementById("SearchMode").value = "NAME";
- Nearby code: SetLabelValue("LastName", "Last Name:"); and if ("CASE" == "CITATION") toggling PNOption style display
- Command exited with code 0, no errors

## Concepts
- JavaScript DOM manipulation
- document.getElementById
- party type search mode switching
- HTML form field control

## Files
- `/tmp/ody_s100b.html`

_Importance: 3 · Confidence: 1_
