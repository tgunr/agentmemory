---
type: Error
title: Browser execution failed during mobile layout check
description: Attempted to run responsive design audit via iframe injection
resource: agentmemory://observation/obs_mxot04uk_6b6bf18cd50b
tags: ["responsive design testing", "iframe injection", "DOM measurement", "browser automation error", "error"]
timestamp: 2026-12-15T14:35:30.572199+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 5
confidence: 1
---
# Summary

An attempt to automate responsive layout testing using an injected iframe and JavaScript measurement script failed. The browser execution tool returned a traceback, indicating an issue with evaluating the JavaScript expressions within the harness environment.

## Facts
- Script intended to check mobile-width (390px) layouts for /admin/login.php, /admin/forgot-password.php, and /reset-password/.
- The script used an iframe-based approach to measure overflow and focusable elements.
- Execution failed with a Python traceback in browser_harness/helpers.py.
- Error occurred during a `js()` call, specifically within `_js_evaluate`.

## Concepts
- responsive design testing
- iframe injection
- DOM measurement
- browser automation error

## Files
- `/admin/login.php`
- `/admin/forgot-password.php`
- `/reset-password/`

_Importance: 5 · Confidence: 1_
