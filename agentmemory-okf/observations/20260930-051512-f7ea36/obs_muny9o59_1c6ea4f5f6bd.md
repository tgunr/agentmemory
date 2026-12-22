---
type: Search
title: Searched for "kilo" pattern in /Users/davec/bin
description: search_files tool returned matches across wordlists and scripts
resource: agentmemory://observation/obs_muny9o59_1c6ea4f5f6bd
tags: ["file search", "pattern matching", "kilo prefix", "search"]
timestamp: 2026-09-30T10:16:00.379545+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 2
confidence: 1
---
# Summary

A file search for the pattern "kilo" in /Users/davec/bin returned 20 matches across multiple files, including configuration references in qdrant_workspace_mapper.py, a URL in laser-calc, unit documentation in timedog, and numerous entries in wordlist files. The search helps identify where "kilo" is used as a directory name, URL component, unit prefix, or dictionary term.

## Facts
- Total count of 20 matches found for pattern "kilo"
- /Users/davec/bin/qdrant_workspace_mapper.py line 50: CONFIG_DIR = Path.home() / ".config" / "kilo"
- /Users/davec/bin/laser-calc line 2 references https://apps-bf0d77a6-1b73-465c-bf98-ca24e5619995-krya5m.d.kiloapps.io/
- /Users/davec/bin/timedog line 42 mentions K, M, G, T for kilo-, mega-, giga-, tera- units
- Wordlist files rockyou-75.txt and the-english.txt contain many "kilo"-prefixed entries

## Concepts
- file search
- pattern matching
- kilo prefix

## Files
- `/Users/davec/bin/qdrant_workspace_mapper.py`
- `/Users/davec/bin/laser-calc`
- `/Users/davec/bin/timedog`
- `/Users/davec/bin/crack/Wordlists/rockyou-75.txt`
- `/Users/davec/bin/crack/Wordlists/the-english.txt`

_Importance: 2 · Confidence: 1_
