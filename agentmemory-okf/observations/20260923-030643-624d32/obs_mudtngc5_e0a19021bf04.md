---
type: FileRead
title: Read browser_use_cli.py source for Browser Use backend integration
description: /Users/davec/.hermes/hermes-agent/tools/browser_use_cli.py
resource: agentmemory://observation/obs_mudtngc5_e0a19021bf04
tags: ["Browser Use CLI", "CDP (Chrome DevTools Protocol)", "browser automation backend", "browser_exec tool", "fileread"]
timestamp: 2026-09-23T08:09:03.603981+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 4
confidence: 1
---
# Summary

Read the Browser Use CLI tool module to understand how the browser-use backend is wired into the agent. The file reveals that selecting browser.backend="browser-use" swaps the default browser tools for a browser_exec tool, and includes a CDP-based tab-pinning preamble to prevent named daemons on shared browsers from clobbering each other's tabs.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tools/browser_use_cli.py
- Module implements Browser Use CLI 3.0 integration (https://browser-use.com) for browser automation
- When browser.backend is "browser-use", the model receives a browser_exec tool instead of default browser tools
- Defines _OWN_TAB_PREAMBLE: injected code that pins named sessions to their own tab via CDP Target.createTarget and switch_tab, keyed by BU_NAME + daemon pid
- Uses _PRIVATE_BROWSER_SENTINEL env var (_HERMES_BU_PRIVATE_BROWSER) for browsers exclusive to a named session; popped before subprocess launch, never exported
- Timeout constants: _DEFAULT_TIMEOUT_S=300, _MIN_TIMEOUT_S=5, _MAX_TIMEOUT_S=1800, _STDERR_CAP_CHARS=4000
- Contains _quiet helper for exception-safe function calls with debug logging
- File output was truncated after approximately line 93

## Concepts
- Browser Use CLI
- CDP (Chrome DevTools Protocol)
- browser automation backend
- browser_exec tool

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_use_cli.py`

_Importance: 4 · Confidence: 1_
