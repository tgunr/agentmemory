---
type: CommandRun
title: Queried BOP InmateLocator JSON and Potter DC links
description: Parsed /tmp/bop_jw.json and extracted relevant links from potter_dc.html
resource: agentmemory://observation/obs_mudw2hp6_3d506faa8eaf
tags: ["BOP inmate locator", "public records search", "Texas e-filing portal", "commandrun"]
timestamp: 2026-09-23T09:16:44.437310+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

The command parsed a local BOP inmate locator JSON file and printed summary fields for all James West records. It also searched the Potter District Clerk HTML for relevant public-record, case, filing, and portal links.

## Facts
- Returned 28 records for last name WEST and first name JAMES from /tmp/bop_jw.json
- Records include ages, races, registration numbers, release codes/dates, and facility names
- Some records show release code R with past release dates; others show blank release code with future projected release dates or UNKNOWN
- Extracted links from potter_dc.html include /page/DCEfile, /page/OpenRecords, /page/PublicDefenders, District Clerk Search Notice PDF, Tyler portal, and Texas e-filing self-help portal
- Command exited successfully with code 0

## Concepts
- BOP inmate locator
- public records search
- Texas e-filing portal

## Files
- `/tmp/bop_jw.json`
- `potter_dc.html`

_Importance: 4 · Confidence: 1_
