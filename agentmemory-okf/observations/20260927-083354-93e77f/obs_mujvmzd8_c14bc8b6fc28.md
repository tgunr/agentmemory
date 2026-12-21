---
type: CommandRun
title: Explored Affinity SDK class structure and getter methods
description: Searched document.js, nodes.js, descriptioninterface.js for Layers class and getters
resource: agentmemory://observation/obs_mujvmzd8_c14bc8b6fc28
tags: ["class inheritance", "getter methods", "Symbol.toStringTag", "commandrun"]
timestamp: 2026-09-27T13:51:17.896392+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

Ran grep and sed commands on /tmp/affinity-sdk to locate getter methods and the Layers class definition across document.js, nodes.js, and descriptioninterface.js, and found a console.log statement in tests/useCases.js. This establishes the structure of key SDK classes for further development work.

## Facts
- document.js:135 contains `get name() {`
- document.js:220 contains `class Layers extends Collection {`
- Layers class constructor is at line 2 relative to class definition
- Layers class has `get [Symbol.toStringTag]()` at line 31
- tests/useCases.js:149 contains `console.log("Changed pixel count: " + sumPixCount)`

## Concepts
- class inheritance
- getter methods
- Symbol.toStringTag

## Files
- `/tmp/affinity-sdk/document.js`
- `/tmp/affinity-sdk/nodes.js`
- `/tmp/affinity-sdk/descriptioninterface.js`
- `/tmp/affinity-sdk/tests/useCases.js`

_Importance: 3 · Confidence: 1_
