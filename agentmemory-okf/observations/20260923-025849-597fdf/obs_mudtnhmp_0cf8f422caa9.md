---
type: CommandRun
title: Extract ASP.NET viewstate fields from HTML
description: Ran Python regex script against /tmp/ody_s100b.html
resource: agentmemory://observation/obs_mudtnhmp_0cf8f422caa9
tags: ["ASP.NET WebForms viewstate", "HTML hidden input extraction", "commandrun"]
timestamp: 2026-09-23T08:09:05.278586+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A Python script parsed hidden ASP.NET WebForms fields from /tmp/ody_s100b.html using regex, extracting the viewstate, eventvalidation, and viewstategenerator tokens. The viewstate and eventvalidation values were saved to text files, likely for replay in a subsequent HTTP request.

## Facts
- __VIEWSTATE value length: 164 characters
- __EVENTVALIDATION value length: 48 characters
- __VIEWSTATEGENERATOR value: C9894ADB
- __VIEWSTATE written to /tmp/ody_vs.txt
- __EVENTVALIDATION written to /tmp/ody_ev.txt

## Concepts
- ASP.NET WebForms viewstate
- HTML hidden input extraction

## Files
- `/tmp/ody_s100b.html`
- `/tmp/ody_vs.txt`
- `/tmp/ody_ev.txt`

_Importance: 4 · Confidence: 1_
