---
type: CommandRun
title: Inspected Affinity SDK exports and class static members
description: Ran sed and grep in /tmp/affinity-sdk to view application.js lines 95-102 and Document export in document.js
resource: agentmemory://observation/obs_mujvp5mw_0988164d4ed2
tags: ["CommonJS module.exports", "JavaScript static getters and methods", "Affinity SDK", "commandrun"]
timestamp: 2026-09-27T13:52:59.333431+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

Explored the Affinity SDK source to confirm the static API surface on the Application class and verify how Document is exported via CommonJS. This helps understand module structure and class design before further modifications.

## Facts
- Working directory was /tmp/affinity-sdk
- application.js lines 95-102 contain static getter `documents` returning `ApplicationDocuments` and static method `alert(message, title)` calling `UiApi.alert(message, title)`
- document.js line 2528 contains `module.exports.Document = Document;`
- Grep pattern searched module.exports lines matching "document" or "Layers", limited to first 3 matches

## Concepts
- CommonJS module.exports
- JavaScript static getters and methods
- Affinity SDK

## Files
- `/tmp/affinity-sdk/application.js`
- `/tmp/affinity-sdk/document.js`

_Importance: 3 · Confidence: 1_
