---
type: file_edit
title: CSS print fix: keep-together class for small tables in VA doc
description: Applied 4 patches to /tmp/va_doc_v2.html to improve HTML-to-PDF pagination
resource: agentmemory://observation/obs_mw91v55h_29c9b1ef3d18
tags: ["CSS print pagination", "page-break-inside", "HTML to PDF layout", "table pagination", "file_edit"]
timestamp: 2026-11-09T09:19:33.074279+00:00
source: agentmemory
session_id: local-dea590cd4dd46651e8c68ac043e0db21e5690339106236d9f290001a269d363f
importance: 3
confidence: 1
---
# Summary

Edited the generated VA letter HTML document in /tmp/va_doc_v2.html to prevent small tables from splitting across PDF pages. Rather than avoiding breaks inside every table row, a targeted `table.keep` class was introduced and applied to the three small tables. Patch verified successfully with a count check.

## Facts
- Replaced CSS rule `tr { page-break-inside: avoid; }` with `table.keep { page-break-inside: avoid; }` in /tmp/va_doc_v2.html
- Added class="keep" to the tables following headings: <h3>What route C actually costs in tax</h3>, <h2>4. What is at risk if it went wrong</h2>, <h2>1. What the VA letter says</h2>
- Verification: file now contains 3 occurrences of `class="keep"`
- Used hermes_tools patch/read_file inside a session kernel; 4 tool calls, 0.02s duration, exit code 0

## Concepts
- CSS print pagination
- page-break-inside
- HTML to PDF layout
- table pagination

## Files
- `/tmp/va_doc_v2.html`

_Importance: 3 · Confidence: 1_
