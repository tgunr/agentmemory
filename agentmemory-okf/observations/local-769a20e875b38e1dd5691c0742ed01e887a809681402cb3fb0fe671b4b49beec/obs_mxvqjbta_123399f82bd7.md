---
type: CommandRun
title: browser_exec failed: missing agent_helpers module
description: Attempted Python navigation to clawhub.ai macos-disk-cleaner page
resource: agentmemory://observation/obs_mxvqjbta_123399f82bd7
tags: ["browser automation", "Python module import error", "browser_exec tool", "commandrun"]
timestamp: 2026-12-20T11:00:50.443410+00:00
source: agentmemory
session_id: local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
importance: 3
confidence: 1
---
# Summary

The browser_exec tool attempted to run Python code that imports the agent_helpers module to navigate to a ClawHub skill page, but the module was not installed, causing ModuleNotFoundError and a non-zero exit code. The timeout argument in the input was ignored because it is not a valid parameter for this tool.

## Facts
- browser_exec ran Python code importing 'agent_helpers' to open https://clawhub.ai/wusuiling-if/skills/macos-disk-cleaner
- Execution failed with ModuleNotFoundError: No module named 'agent_helpers'
- 'timeout' is not a valid parameter for browser_exec; valid parameters are code, session, timeout_s, local
- Browser live URL opened: https://live.browser-use.com#wss=...
- Workspace directory: /Users/davec/.hermes/profiles/desktop/cache/browser-use/workspace/local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec
- browser-harness update available: 0.1.13 -> 0.1.16

## Concepts
- browser automation
- Python module import error
- browser_exec tool

## Files
- `/Users/davec/.hermes/profiles/desktop/cache/browser-use/workspace/local-769a20e875b38e1dd5691c0742ed01e887a809681402cb3fb0fe671b4b49beec`

_Importance: 3 · Confidence: 1_
