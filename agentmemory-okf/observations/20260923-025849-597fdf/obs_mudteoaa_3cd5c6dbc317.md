---
type: CommandRun
title: Extract TDCJ inmate records from HTML table
description: Python regex parsing of tdcj_res2.html yielded 3 inmate rows
resource: agentmemory://observation/obs_mudteoaa_3cd5c6dbc317
tags: ["HTML table parsing", "regex", "web scraping", "commandrun"]
timestamp: 2026-09-23T08:02:13.996655+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A Python script was executed in the terminal to scrape tabular data from tdcj_res2.html, extracting three inmate records with TDCJ numbers, demographics, release dates, and unit assignments. The parsing used regex on table rows and cells, unescaped HTML entities, and cleaned whitespace before printing pipe-delimited output.

## Facts
- Parsed HTML file /tmp/tdcj_res2.html using regex to extract <tr> and <td>/<th> cells
- Output contains 3 inmate records: WEST JAMES (02606041), WEST JAMES DYLIN (02564222), WEST JAMES EDWARD (02305985)
- Columns extracted: Name, TDCJ Number, Race, Gender, Projected Release Date, Unit of Assignment, Age
- Command exited with code 0 and no error

## Concepts
- HTML table parsing
- regex
- web scraping

## Files
- `/tmp/tdcj_res2.html`

_Importance: 4 · Confidence: 1_
