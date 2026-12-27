---
type: CommandRun
title: himalaya envelope list produced empty/invalid JSON, Python json.load failed
description: terminal command via cron task
resource: agentmemory://observation/obs_my2vptpj_e3bca125b179
tags: ["himalaya email CLI", "JSON decode error", "pipeline exit code masking", "commandrun"]
timestamp: 2026-12-25T11:00:14.887949+00:00
source: agentmemory
session_id: local-93dabe4ee6308cf14c6af27060964f2c082b676b55d4317db080b6ff1129c7b3
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to list Gmail email envelopes via himalaya and parse them as JSON with python3. The python step raised JSONDecodeError because himalaya emitted no valid JSON on stdout. The pipeline's exit_code 0 came from head -70, masking the real failure; per the tool hint, the run should be treated as FAILED and re-run without piping to see the true exit code and full output.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail -s 60 --output json 2>/dev/null piped to python3 JSON parser then head -70
- Failure: json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0) — stdin was empty or not valid JSON
- Reported exit_code 0 is from the last pipeline element (head -70), not from himalaya or python; command must be treated as FAILED
- Python interpreter: /Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/lib/python3.14
- Outer tool status: ok, is_error: false, error_message: null despite the inner failure
- task_id: cron:4146a8cc1cca:5dece541d8d54dcdb334674ac126884b

## Concepts
- himalaya email CLI
- JSON decode error
- pipeline exit code masking

_Importance: 5 · Confidence: 1_
