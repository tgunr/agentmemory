---
type: FileRead
title: PopClip JavaScript environment documentation read
description: Read /tmp/popclip-js-environment.md via read_file tool
resource: agentmemory://observation/obs_mxucfu1r_d49810e1c0a1
tags: ["PopClip JavaScript extension API", "popclip global object", "JavaScript sandbox environment", "fileread"]
timestamp: 2026-12-19T11:38:26.655193+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 3
confidence: 1
---
# Summary

Read PopClip JavaScript environment reference documentation describing the global popclip object, its readonly properties for accessing selected text and context, and available methods for clipboard, URL, key press, and AppleScript operations. The content serves as API reference for building PopClip extensions.

## Facts
- File path: /tmp/popclip-js-environment.md
- Tool used: read_file, duration: 63ms, status: ok
- PopClip predefines global objects/functions for extensions, documented at popclip.app/dev/api/
- Global popclip object has readonly properties: popclip.input.text, matchedText, regexResult, html, markdown, data.urls, context.browserUrl/Title, context.appName/Identifier, modifiers (command/option/shift/control), options
- Global popclip methods: pasteText(), copyText(), showText(), openUrl(), pressKey(), pressKeys(), runAppleScript(), runAppleScriptFile()
- TypeScript definitions available at https://www.popclip.app/dev/popclip.d.ts
- Scripts run in a secure JavaScript sandbox that cannot access the filesystem

## Concepts
- PopClip JavaScript extension API
- popclip global object
- JavaScript sandbox environment

## Files
- `/tmp/popclip-js-environment.md`

_Importance: 3 · Confidence: 1_
