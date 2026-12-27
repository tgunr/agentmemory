---
type: CommandRun
title: himalaya envelope list failed with JSON decode error
description: Terminal pipeline parsing email envelopes as JSON received empty/invalid input
resource: agentmemory://observation/obs_my2vptfp_291a745d1942
tags: ["himalaya email CLI", "JSON pipeline parsing", "misleading exit code in pipe", "メールエンベロープ取得", "commandrun"]
timestamp: 2026-12-25T11:00:14.533780+00:00
source: agentmemory
session_id: local-93dabe4ee6308cf14c6af27060964f2c082b676b55d4317db080b6ff1129c7b3
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes via himalaya and parse them as JSON with python3, but the JSON parser received empty input and raised JSONDecodeError. The reported exit_code 0 belongs to head in the pipeline, not the failing command, so the run must be treated as failed and re-run without piping to obtain the real exit code and full output.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -s 60 --output json 2>/dev/null piped to python3 JSON parser then head -60
- Error: json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0) — stdin was empty or not valid JSON
- tool_output exit_code: 0, but this is the exit code of head, not the python/himalaya command; run is FAILED per hint
- is_error: false, status: ok in wrapper, but actual command failed
- Cutoff date used in parser: 2026-12-24 05:00
- Task ID: cron:4146a8cc1cca:5dece541d8d54dcdb334674ac126884b
- Python path: /Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/lib/python3.14

## Concepts
- himalaya email CLI
- JSON pipeline parsing
- misleading exit code in pipe
- メールエンベロープ取得

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
