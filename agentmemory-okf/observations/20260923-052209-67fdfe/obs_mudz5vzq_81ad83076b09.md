---
type: Error
title: Browser harness daemon failed to start
description: Medium sign-in page navigation attempt aborted
resource: agentmemory://observation/obs_mudz5vzq_81ad83076b09
tags: ["browser automation", "browser-harness daemon", "browser_exec tool failure", "error"]
timestamp: 2026-09-23T10:43:21.781024+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 4
confidence: 1
---
# Summary

A browser automation attempt to navigate to Medium's sign-in page and extract form field metadata failed because the browser-harness daemon did not start. No page interaction occurred, and the error points to a daemon log file for troubleshooting.

## Facts
- browser_exec tool invocation failed with exit code 1 and success=false
- Intended to open https://medium.com/m/signin and extract visible form fields, submit buttons, and social login links via JS
- Stderr: "browser-harness: daemon default didn't come up -- check /Users/davec/.config/browser-harness/tmp/bu-default.log"
- Workspace directory: /Users/davec/.hermes/cache/browser-use/workspace/20260923_052209_67fdfe
- No page load or DOM query occurred because the browser daemon never came up

## Concepts
- browser automation
- browser-harness daemon
- browser_exec tool failure

## Files
- `/Users/davec/.config/browser-harness/tmp/bu-default.log`
- `/Users/davec/.hermes/cache/browser-use/workspace/20260923_052209_67fdfe`

_Importance: 4 · Confidence: 1_
