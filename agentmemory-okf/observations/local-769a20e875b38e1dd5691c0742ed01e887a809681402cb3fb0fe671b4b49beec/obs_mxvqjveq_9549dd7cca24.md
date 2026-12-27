---
type: CommandRun
title: browser_exec failed: NameError JSON not defined
description: Attempted to extract source code links from a webpage via injected JavaScript
resource: agentmemory://observation/obs_mxvqjveq_9549dd7cca24
tags: ["browser automation", "JavaScript injection", "Python NameError", "commandrun"]
timestamp: 2026-12-20T11:01:15.840732+00:00
source: agentmemory
session_id: local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
importance: 3
confidence: 1
---
# Summary

A browser_exec command attempted to extract source code links from a webpage by injecting JavaScript, but failed because the Python script used JSON.stringify instead of Python's json.dumps. The error occurred during exec() in browser_harness/run.py. No links were extracted and the task needs to be retried with correct Python syntax.

## Facts
- Tool: browser_exec executed Python code to find GitHub/source links on a page
- Error: NameError: name 'JSON' is not defined at executed script line 3
- Cause: Python code used JSON.stringify (JavaScript syntax) instead of Python's json module
- Exit code: 1, success: false, no output produced
- Workspace: /Users/davec/.hermes/profiles/desktop/cache/browser-use/workspace/local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
- Code executed via exec() in browser_harness/run.py line 406
- timeout parameter ignored; valid parameters are code, session, timeout_s, local

## Concepts
- browser automation
- JavaScript injection
- Python NameError

## Files
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/f6e7cbbd93f748d9a0ad06baf90b9951/venv/lib/python3.14/site-packages/browser_harness/run.py`

_Importance: 3 · Confidence: 1_
