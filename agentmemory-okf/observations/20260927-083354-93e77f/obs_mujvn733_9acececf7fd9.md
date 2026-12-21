---
type: CommandRun
title: Read DocumentPreset and Layers classes from document.js
description: sed extraction of lines 125-150 and 220-240 in /tmp/affinity-sdk/document.js
resource: agentmemory://observation/obs_mujvn733_9acececf7fd9
tags: ["document.js", "DocumentPreset class", "Layers class", "Collection pattern", "generator function", "NodesModule", "commandrun"]
timestamp: 2026-09-27T13:51:27.899450+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

Extracted two sections of /tmp/affinity-sdk/document.js using sed. The first section shows the DocumentPreset class API surface with static enumeration and instance property getters. The second section shows the Layers collection class built on a generator over NodesModule node children, with reverse and recursive all traversal support.

## Facts
- DocumentPreset class exposes static get all() that enumerates presets via DocumentPreset.enumerateAll
- DocumentPreset instance getters include name, units, imagePlacement, and isTransparentBackground backed by DocumentPresetApi native calls
- Layers class extends Collection with a generator function iterating over node children via NodesModule.getNodeChildren
- Layers supports reverse() and an all property that returns recursive layer traversal
- Command exited with code 0 and no error

## Concepts
- document.js
- DocumentPreset class
- Layers class
- Collection pattern
- generator function
- NodesModule

## Files
- `/tmp/affinity-sdk/document.js`

_Importance: 3 · Confidence: 1_
