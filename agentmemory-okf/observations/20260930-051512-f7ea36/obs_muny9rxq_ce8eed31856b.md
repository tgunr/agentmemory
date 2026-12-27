---
type: Search
title: Search for kilo_usage across Hermes config
description: Searched /Users/davec/.hermes for pattern "kilo_usage"
resource: agentmemory://observation/obs_muny9rxq_ce8eed31856b
tags: ["kilo_usage", "Hermes scripts", "status file collector", "Python Swift interop", "search"]
timestamp: 2026-09-30T10:16:05.292643+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 3
confidence: 1
---
# Summary

A file search for "kilo_usage" in /Users/davec/.hermes surfaced 12 matches across a Swift UI bar, a Python usage collector script, a .gitignore, and an API reference doc. The Swift component reads JSON status output produced by the Python collector, which exposes fetch_kilo_usage() and writes both .json and .txt status files that are gitignored.

## Facts
- Search returned 12 total matches across 4 files
- /Users/davec/.hermes/scripts/KiloUsageBar.src/main.swift reads ~/.hermes/scripts/kilo_usage_status.json and references kilo_usage.py at lines 16-17
- /Users/davec/.hermes/scripts/kilo_usage.py defines STATUS_JSON and STATUS_TXT paths (lines 31-32) and contains fetch_kilo_usage(api_key) at line 245
- /Users/davec/.hermes/.gitignore excludes scripts/kilo_usage_status.json and scripts/kilo_usage_status.txt (lines 26-27)
- /Users/davec/.hermes/skills/research/provider-catalogs/references/kilo-usage-api.md documents kilo_usage.py as a per-session aware collector writing status txt/json files

## Concepts
- kilo_usage
- Hermes scripts
- status file collector
- Python Swift interop

## Files
- `/Users/davec/.hermes/scripts/KiloUsageBar.src/main.swift`
- `/Users/davec/.hermes/scripts/kilo_usage.py`
- `/Users/davec/.hermes/.gitignore`
- `/Users/davec/.hermes/skills/research/provider-catalogs/references/kilo-usage-api.md`

_Importance: 3 · Confidence: 1_
