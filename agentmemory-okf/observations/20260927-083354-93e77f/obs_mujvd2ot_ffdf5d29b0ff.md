---
type: CommandRun
title: Inspected application.js module exports
description: Ran tail and grep on /tmp/affinity-sdk/application.js
resource: agentmemory://observation/obs_mujvd2ot_ffdf5d29b0ff
tags: ["CommonJS module exports", "Node.js module pattern", "backwards compatibility alias", "commandrun"]
timestamp: 2026-09-27T13:43:35.641446+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

The command inspected the tail of application.js and its module.exports declarations. It confirmed the file is a CommonJS module exporting Application, BuildKind, UiParadigm, and a backwards-compatible app alias for Application, plus static property getters on the Application class with one deprecated accessor.

## Facts
- File path: /tmp/affinity-sdk/application.js
- module.exports.Application = Application at line 238
- module.exports.BuildKind = BuildKind at line 239
- module.exports.UiParadigm = UiParadigm at line 240
- module.exports.app = Application (backwards compatibility alias) at line 243
- Application class exposes static getters: settings, userDesktopPath, resourcesPath
- Deprecated getter getUserDesktopPath emits console.warn and delegates to userDesktopPath
- Command exit code: 0, no errors

## Concepts
- CommonJS module exports
- Node.js module pattern
- backwards compatibility alias

## Files
- `/tmp/affinity-sdk/application.js`

_Importance: 3 · Confidence: 1_
