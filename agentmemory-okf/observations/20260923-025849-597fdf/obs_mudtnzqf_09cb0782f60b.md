---
type: discovery
title: Discovered Odyssey court search form parameters
description: Parsed /tmp/ody_s100b.html to extract SearchType and SearchMode values
resource: agentmemory://observation/obs_mudtnzqf_09cb0782f60b
tags: ["web form reverse engineering", "HTML form parameter extraction", "Odyssey court system", "discovery"]
timestamp: 2026-09-23T08:09:28.738485+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

A Python script parsed a saved HTML page from an Odyssey court system to reverse-engineer its search form. It located the SearchSubmit button and extracted multiple SearchType.value assignments (CASE, PARTY, JUDOFFC, MAGIST, DATERANGE, CITATION), revealing the valid search categories used by the form's POST parameters.

## Facts
- Command ran a Python script against /tmp/ody_s100b.html to find search form submit parameters
- SearchSubmit button located: id="SearchSubmit" /
- SearchType.value assignments found: CASE, PARTY, JUDOFFC, MAGIST, DATERANGE, CITATION
- Exit code 0, no errors

## Concepts
- web form reverse engineering
- HTML form parameter extraction
- Odyssey court system

## Files
- `/tmp/ody_s100b.html`

_Importance: 5 · Confidence: 1_
