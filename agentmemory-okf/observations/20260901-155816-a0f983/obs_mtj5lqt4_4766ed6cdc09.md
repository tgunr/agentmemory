---
type: CommandRun
title: chatgpt_to_okf.py crashes with AttributeError on None message
description: Terminal pipeline masked real exit code; python script failed before finishing
resource: agentmemory://observation/obs_mtj5lqt4_4766ed6cdc09
tags: ["Python NoneType AttributeError", "pipeline exit code masking", "ChatGPT export conversation conversion", "defensive dictionary access with .get()", "commandrun"]
timestamp: 2026-09-01T21:02:47.792958+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 5
confidence: 1
---
# Summary

The ChatGPT-to-OKF conversion script crashed while processing the 40th conversation (or later), hitting a None message object when extracting DALL-E metadata prompt. Because the command was piped through wc -l, the shell reported exit_code 0 from the last pipeline segment, hiding the Python traceback failure. The script needs to guard against None messages before accessing nested dict keys.

## Facts
- Script loaded 406 conversations from /tmp/chatgpt-export/User Online Activity
- AttributeError: 'NoneType' object has no attribute 'get' at line 79 in extract_text
- Failing line: name = p.get("metadata", {}).get("dalle", {}).get("prompt") or "" — p is None
- Traceback shows failure propagated from render() at line 97 to main() at line 121
- Reported exit_code 0 belongs to wc -l in the pipeline, not the python script — run failed
- Hint instructs re-running without pipes to get the real exit code

## Concepts
- Python NoneType AttributeError
- pipeline exit code masking
- ChatGPT export conversation conversion
- defensive dictionary access with .get()

## Files
- `/Users/davec/.hermes/scripts/chatgpt_to_okf.py`
- `/tmp/chatgpt-export/User Online Activity`

_Importance: 5 · Confidence: 1_
