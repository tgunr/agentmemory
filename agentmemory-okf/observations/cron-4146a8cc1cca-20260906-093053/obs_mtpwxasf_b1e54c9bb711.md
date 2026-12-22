---
type: CommandRun
title: JSON parsing of spillover cache files fails with Extra data error
description: python3 diagnostic script reading three chatcmpl-tool cache files
resource: agentmemory://observation/obs_mtpwxasf_b1e54c9bb711
tags: ["JSON deserialization", "nested JSON parsing", "JSONDecodeError", "spillover cache", "commandrun"]
timestamp: 2026-09-06T14:34:13.593544+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_093053
importance: 4
confidence: 1
---
# Summary

A Python diagnostic script attempted to deserialize nested JSON from three Hermes spillover cache files but failed on the first json.loads call with an "Extra data" error, indicating the file content is not a single JSON document (likely multiple objects or trailing data). The script was meant to strip a leading '<', parse outer JSON, then inner JSON from outer['output'], and print filtered output lines excluding timestamps and warnings.

## Facts
- Targeted files: /Users/davec/.hermes/cache/spillover/chatcmpl-tool-b2006bfccc4de528.txt, chatcmpl-tool-912351f3e6de382d.txt, chatcmpl-tool-bb61952de8cfe7eb.txt
- Error: json.decoder.JSONDecodeError: Extra data at line 1 column 5 (char 4)
- Failure occurred at outer = json.loads(raw) on line 13 of the script
- Script lstrips a leading < character from raw file text before json.loads
- Intended flow: parse outer JSON, parse inner JSON from outer['output'], extract inner['output'], filter out lines starting with '2026-' or containing 'WARN', print first 1400 chars
- Terminal exit_code reported as 0 with null error despite the Python traceback

## Concepts
- JSON deserialization
- nested JSON parsing
- JSONDecodeError
- spillover cache

## Files
- `/Users/davec/.hermes/cache/spillover/chatcmpl-tool-b2006bfccc4de528.txt`
- `/Users/davec/.hermes/cache/spillover/chatcmpl-tool-912351f3e6de382d.txt`
- `/Users/davec/.hermes/cache/spillover/chatcmpl-tool-bb61952de8cfe7eb.txt`

_Importance: 4 · Confidence: 1_
