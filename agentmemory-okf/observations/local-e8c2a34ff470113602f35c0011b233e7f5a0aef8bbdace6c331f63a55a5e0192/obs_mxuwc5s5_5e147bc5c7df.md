---
type: CommandRun
title: Inspect PopClip SQLite ZOPTIONVALUE schema and rows
description: sqlite3 query against PopClip's application database on macOS
resource: agentmemory://observation/obs_mxuwc5s5_5e147bc5c7df
tags: ["sqlite3 schema inspection", "PopClip database", "Core Data table naming (Z_ prefix)", "POPCLIP_OPTION value storage", "macOS Application Support data", "commandrun"]
timestamp: 2026-12-19T20:55:27.557845+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 3
confidence: 1
---
# Summary

A read-only sqlite3 inspection of PopClip's Core Data-style database dumped the ZOPTIONVALUE table schema and its two current rows. The rows store option values for two extension layout items: a URL "template" option (DuckDuckGo search URL) and a "term" option referencing "iTerm2 v2.9+". This reveals how PopClip extensions store their configurable option values (ZIDENTIFIER = option key, ZSTRINGVALUE = value, linked via ZRECORDIDENTIFIER/ZLAYOUTITEMIDENTIFIER).

## Facts
- Command: sqlite3 "/Users/davec/Library/Application Support/PopClip/Data/PopClip.sqlite" ".schema ZOPTIONVALUE" "select * from ZOPTIONVALUE;" 2>&1 | head -50
- Ran as device "user" with timeout 60s; completed in 47ms, exit_code 0, no error
- Schema: CREATE TABLE ZOPTIONVALUE ( Z_PK INTEGER PRIMARY KEY, Z_ENT INTEGER, Z_OPT INTEGER, ZBOOLVALUE INTEGER, ZKIND INTEGER, ZIDENTIFIER VARCHAR, ZLAYOUTITEMIDENTIFIER VARCHAR, ZRECORDIDENTIFIER VARCHAR, ZSTRINGVALUE VARCHAR )
- Row 1: Z_PK=1, Z_ENT=3, Z_OPT=2, ZBOOLVALUE=0, ZKIND=1, ZIDENTIFIER=template, ZLAYOUTITEMIDENTIFIER=01kz9f1gdzvqp5qh7sc574bd26, ZRECORDIDENTIFIER=01kz9f1ge0mg4cg0ybg1c7zq74, ZSTRINGVALUE=https://duckduckgo.com/?t=h_&q=***
- Row 2: Z_PK=2, Z_ENT=3, Z_OPT=2, ZBOOLVALUE=0, ZKIND=1, ZIDENTIFIER=term, ZLAYOUTITEMIDENTIFIER=01kz9f1ge15apc542qzt9xt0aq, ZRECORDIDENTIFIER=01kz9f1ge15apc542qzt9xt0ar, ZSTRINGVALUE=iTerm2 v2.9+
- Only 2 rows exist in ZOPTIONVALUE at query time

## Concepts
- sqlite3 schema inspection
- PopClip database
- Core Data table naming (Z_ prefix)
- POPCLIP_OPTION value storage
- macOS Application Support data

## Files
- `/Users/davec/Library/Application Support/PopClip/Data/PopClip.sqlite`

_Importance: 3 · Confidence: 1_
