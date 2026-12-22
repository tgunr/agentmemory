---
type: CommandRun
title: Parsed ASP.NET Web Forms fields from saved HTML
description: Terminal script inspected /tmp/ody_s100b.html for viewstate, event validation, generator, and category checkboxes
resource: agentmemory://observation/obs_mudtndde_a1d7b3d9b614
tags: ["ASP.NET Web Forms", "__VIEWSTATE", "__EVENTVALIDATION", "__VIEWSTATEGENERATOR", "HTML regex parsing", "checkbox form state", "commandrun"]
timestamp: 2026-09-23T08:08:59.756949+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A terminal script parsed a saved HTML page from /tmp/ody_s100b.html to locate ASP.NET Web Forms hidden state and case category checkboxes. The hidden state fields were absent or empty, but all four category checkboxes were present and checked. This affects any subsequent automated form submission because the usual viewstate tokens cannot be recovered from that file.

## Facts
- The Python regex extraction reported VIEWSTATE length 0 and EVENTVALIDATION length 0.
- __VIEWSTATEGENERATOR was empty in the saved HTML.
- The script wrote extracted viewstate and event validation text to /tmp/ody_vs.txt and /tmp/ody_ev.txt.
- Checkbox inputs were found for chkCriminal, chkFamily, chkCivil, and chkProbate, each with display:none and checked attributes.
- The terminal command exited with code 0 and no error output.

## Concepts
- ASP.NET Web Forms
- __VIEWSTATE
- __EVENTVALIDATION
- __VIEWSTATEGENERATOR
- HTML regex parsing
- checkbox form state

## Files
- `/tmp/ody_s100b.html`
- `/tmp/ody_vs.txt`
- `/tmp/ody_ev.txt`

_Importance: 5 · Confidence: 1_
