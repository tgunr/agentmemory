---
type: CommandRun
title: Extract form fields from TDCJ HTML search page
description: Ran Python regex over /tmp/tdcj_start.html to list non-hidden form inputs
resource: agentmemory://observation/obs_mudwbdh4_72d71f901474
tags: ["HTML form parsing", "TDCJ inmate search", "form field extraction", "commandrun"]
timestamp: 2026-09-23T09:23:38.869985+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A Python script scanned /tmp/tdcj_start.html and printed all non-hidden form fields, revealing a TDCJ inmate search form with name, TDCJ number, and SID text inputs, gender and race dropdowns, and a Search submit button. This maps the form's input surface for potential automation or testing.

## Facts
- Parsed /tmp/tdcj_start.html for input/select/option tags, skipping hidden and CSRF fields
- Text inputs found: lastName, firstName, tdcj (maxlength 8), sid (maxlength 8)
- Select fields: gender (ALL, F, M) and race (ALL, I, A, B, H, W, U)
- Submit button: Search, id btnSearch, name btnSearch, class button
- Command exited with code 0, no errors

## Concepts
- HTML form parsing
- TDCJ inmate search
- form field extraction

## Files
- `/tmp/tdcj_start.html`

_Importance: 4 · Confidence: 1_
