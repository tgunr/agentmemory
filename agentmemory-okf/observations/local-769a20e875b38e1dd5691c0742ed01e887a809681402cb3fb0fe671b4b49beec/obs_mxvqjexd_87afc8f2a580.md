---
type: CommandRun
title: browser_exec module import failed
description: Attempted to navigate to clawhub.ai via browser_exec Python tool
resource: agentmemory://observation/obs_mxvqjexd_87afc8f2a580
tags: ["browser automation", "Python module import error", "browser_exec tool", "commandrun"]
timestamp: 2026-12-20T11:00:54.479650+00:00
source: agentmemory
session_id: local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
importance: 4
confidence: 1
---
# Summary

The browser_exec tool failed to execute Python code intended to navigate to a skill page on clawhub.ai. The failure occurred because the browser_exec module was not importable in the execution environment, and the 'timeout' parameter was also unrecognized. This prevented fetching the macos-disk-cleaner skill source page.

## Facts
- Tool: browser_exec
- Hook: post_tool_call
- Target URL: https://clawhub.ai/wusuiling-if/skills/macos-disk-cleaner
- Error: ModuleNotFoundError: No module named 'browser_exec'
- Invalid parameter: 'timeout' is not valid; valid parameters are code, session, timeout_s, local
- Workspace path: /Users/davec/.hermes/profiles/desktop/cache/browser-use/workspace/local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
- Traceback originated in browser_harness/run.py line 406 calling exec(code, globals())
- Module spec attempted: hermes_browser_use_shot at /Users/davec/.hermes/hermes-agent/tools/browser_use_shot.py

## Concepts
- browser automation
- Python module import error
- browser_exec tool

## Files
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/f6e7cbbd93f748d9a0ad06baf90b9951/venv/lib/python3.14/site-packages/browser_harness/run.py`
- `/Users/davec/.hermes/hermes-agent/tools/browser_use_shot.py`

_Importance: 4 · Confidence: 1_
