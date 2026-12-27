---
type: CommandRun
title: Nightly OKF indexing job checked: zero docs processed
description: Terminal command verified indexer processes, indexed doc count, and nightly log output
resource: agentmemory://observation/obs_mxu7t5td_5725d3d7c518
tags: ["OKF agent memory nightly indexing", "pgrep process check", "indexed.json document count", "bundle output directory", "commandrun"]
timestamp: 2026-12-19T09:28:50.353833+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command confirmed the OKF agent memory nightly indexer is running (two processes) but found no chatgpt source files to ingest. Only 2 documents exist in indexed.json and the nightly run converted/wrote zero documents to the bundle, indicating the pipeline ran cleanly but with no new input data.

## Facts
- Command ran for ~91s (sleep 90) then checked processes, indexed.json, and nightly.log; exit code 0, no error
- Two processes matched pgrep pattern 'okf_to_agentmemory|nightly_okf_index': PIDs 2579995 and 2581566
- /home/davec/data/okf/indexed.json contains 2 indexed documents
- Nightly log reports no source dir found for '/tmp/chatgpt-export/User Online Activity' or '/home/davec/data/okf/raw/chatgpt'
- Conversion stats: converted=0 empty=0 errors=0 total=0; bundle docs written: 0 to /home/davec/data/okf/bundle
- Output staging dir: /home/davec/data/okf/incoming/abacus
- Command was auto-approved due to script execution via python3 -c flag under a saved 'always' approval

## Concepts
- OKF agent memory nightly indexing
- pgrep process check
- indexed.json document count
- bundle output directory

## Files
- `/home/davec/data/okf/indexed.json`
- `/home/davec/data/okf/nightly.log`
- `/home/davec/data/okf/raw/chatgpt`
- `/home/davec/data/okf/incoming/abacus`
- `/home/davec/data/okf/bundle`

_Importance: 4 · Confidence: 1_
