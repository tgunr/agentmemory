---
type: Error
title: Probe script fails: build_feedback_artifact() signature mismatch
description: Ran probe script against imgtagplus-fork venv; script exited with TypeError
resource: agentmemory://observation/obs_muqhpp22_ef3842f1b664
tags: ["Python TypeError", "function signature mismatch", "build_feedback_artifact", "probe script", "traceback", "反馈产物构建", "error"]
timestamp: 2026-10-02T04:55:53.112160+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

The probe script /tmp/probe_imgtag_api.py failed during execution because it called build_feedback_artifact() with one positional argument while the function in the imgtagplus-fork project accepts zero. This likely indicates a signature change or wrong API usage in the probe versus the current code. The stdout was empty and only the traceback tail was shown, so the full call site still needs inspection in /tmp/probe_err.txt.

## Facts
- Ran .venv/bin/python /tmp/probe_imgtag_api.py from /Users/davec/Desktop/DXF/imgtagplus-fork with a 180s timeout
- Pre-run cleanup removed /tmp/probe_imgtag; the script's directory dependency appears to be expected
- Outputs captured to /tmp/probe_out.txt and /tmp/probe_err.txt; script exited with EXIT=1
- stderr tail shows: TypeError: build_feedback_artifact() takes 0 positional arguments but 1 was given
- Output shows a multi-line dict/argument literal in the traceback spanning ~4 lines before the closing paren
- Terminal hook reported exit_code 0 for the shell itself, but the python process exited 1
- Command was flagged (delete in root path) and auto-approved by smart approval

## Concepts
- Python TypeError
- function signature mismatch
- build_feedback_artifact
- probe script
- traceback
- 反馈产物构建

## Files
- `/tmp/probe_imgtag_api.py`
- `/tmp/probe_out.txt`
- `/tmp/probe_err.txt`
- `/tmp/probe_imgtag`

_Importance: 5 · Confidence: 1_
