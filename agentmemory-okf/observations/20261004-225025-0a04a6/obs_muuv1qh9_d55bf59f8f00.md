---
type: Search
title: Search for hermes-agent runpy sys.path insertion found matches only in hidden session dumps
description: Searched /Users/davec/.hermes for a regex linking sys.path.insert, hermes-agent, and runpy
resource: agentmemory://observation/obs_muuv1qh9_d55bf59f8f00
tags: ["search_files", "hidden files and gitignored files", "Python sys.path insertion", "hermes-agent", "runpy", "session request dumps", "search"]
timestamp: 2026-10-05T06:20:14.539679+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 2
confidence: 1
---
# Summary

A regex search in the .hermes directory found no matches in visible files but reported 109 matches across 50 hidden or gitignored session request dump files. These dumps contain code snippets involving sys.path insertion, hermes-agent, and runpy, so the search results are only accessible by including hidden or gitignored files.

## Facts
- Search path was /Users/davec/.hermes with pattern sys\.path\.insert\(0,\s*.*hermes-agent.*runpy, context 3, limit 15.
- 0 matches were found in visible files.
- 109 matches exist in 50 hidden or gitignored files, which are excluded by default.
- Example matching file: /Users/davec/.hermes/sessions/request_dump_20261004_225025_0a04a6_20261004_234920_057276.json
- Additional example file: /Users/davec/.hermes/sessions/request_dump_20261004_225025_0a04a6_20261004_225454_498873.json

## Concepts
- search_files
- hidden files and gitignored files
- Python sys.path insertion
- hermes-agent
- runpy
- session request dumps

## Files
- `/Users/davec/.hermes/sessions/request_dump_20261004_225025_0a04a6_20261004_234920_057276.json`
- `/Users/davec/.hermes/sessions/request_dump_20261004_225025_0a04a6_20261004_225454_498873.json`

_Importance: 2 · Confidence: 1_
