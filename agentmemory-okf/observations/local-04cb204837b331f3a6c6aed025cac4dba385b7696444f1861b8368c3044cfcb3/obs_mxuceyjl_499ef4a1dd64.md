---
type: Search
title: PopClip JavaScript extension API documentation retrieved
description: web_search for PopClip JS environment globals and pasteboard API
resource: agentmemory://observation/obs_mxuceyjl_499ef4a1dd64
tags: ["PopClip JavaScript extension", "pasteboard API", "JavaScriptCore sandbox", "search"]
timestamp: 2026-12-19T11:37:45.825317+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

A web search returned PopClip developer documentation detailing the JavaScript environment for extensions. The results cover the popclip global object (input properties and UI methods like showText/showSuccess) and the pasteboard global for clipboard access, confirming the extension runs in a sandboxed JavaScriptCore engine without filesystem access.

## Facts
- PopClip JavaScript actions run in Apple's JavaScriptCore sandbox with no filesystem access
- Key globals: popclip.input.text, popclip.input.matchedText, popclip.showText(), popclip.showSuccess(), popclip.showFailure(), popclip.showSettings(), popclip.pasteText(), popclip.copyText(), popclip.revealFile()
- pasteboard.text provides read/write access to macOS clipboard plain text
- Async/await is supported (e.g., await sleep(5000))
- Documentation sources: https://www.popclip.app/dev/js-environment and https://www.popclip.app/dev/all

## Concepts
- PopClip JavaScript extension
- pasteboard API
- JavaScriptCore sandbox

_Importance: 5 · Confidence: 1_
