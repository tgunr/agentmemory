---
type: CommandRun
title: Searched filesystem for eufy-related files using mdfind
description: macOS Spotlight metadata search for text content containing "eufy"
resource: agentmemory://observation/obs_mtk8ew78_e3a8481aa52a
tags: ["mdfind", "Spotlight metadata search", "eufyMake Studio", "IndexedDB", "commandrun"]
timestamp: 2026-09-02T15:09:13.209040+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 5
confidence: 1
---
# Summary

Ran an mdfind Spotlight search to locate all files on the system containing "eufy" in their text content. Results primarily surface eufyMake Studio application data (CEF IndexedDB, debug logs) and Neo browser IndexedDB databases for eufymake.com domains, along with various browser extensions and logs that incidentally reference eufy. The count output was truncated and not captured.

## Facts
- Command: mdfind 'kMDItemTextContent == "*eufy*"' piped to head -50 and wc -l
- Found /Users/davec/Library/Application Support/eufyMake Studio Profile/CEF/UserData/IndexedDB/file__0.indexeddb.leveldb/LOG and LOG.old
- Found /Users/davec/Library/Application Support/eufyMake Studio Profile/CEF/debug.log
- Found Neo browser IndexedDB entries for https_us.eufymake.com and https_www.eufymake.com
- Output truncated; wc -l count not visible in truncated output

## Concepts
- mdfind
- Spotlight metadata search
- eufyMake Studio
- IndexedDB

## Files
- `/Users/davec/Library/Application Support/eufyMake Studio Profile/CEF/UserData/IndexedDB/file__0.indexeddb.leveldb/LOG`
- `/Users/davec/Library/Application Support/eufyMake Studio Profile/CEF/UserData/IndexedDB/file__0.indexeddb.leveldb/LOG.old`
- `/Users/davec/Library/Application Support/eufyMake Studio Profile/CEF/debug.log`
- `/Users/davec/Library/Application Support/Neo/Default/IndexedDB/https_us.eufymake.com_0.indexeddb.leveldb/LOG`
- `/Users/davec/Library/Application Support/Neo/Default/IndexedDB/https_www.eufymake.com_0.indexeddb.leveldb/LOG`

_Importance: 5 · Confidence: 1_
