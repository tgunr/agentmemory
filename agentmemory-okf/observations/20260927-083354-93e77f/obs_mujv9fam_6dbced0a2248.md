---
type: CommandRun
title: Document class and layer access patterns in document.js
description: grep exploration of /tmp/affinity-sdk/document.js
resource: agentmemory://observation/obs_mujv9fam_6dbced0a2248
tags: ["Document class", "Layers collection", "layer access getter", "HandleObject pattern", "commandrun"]
timestamp: 2026-09-27T13:40:45.355295+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

Ran a terminal grep to locate the Document class and layer access mechanisms in document.js. Found that Document exposes layers via a getter that constructs a Layers collection over the root node handle, which is central to document structure navigation in the Affinity SDK.

## Facts
- class Document extends HandleObject is defined at line 245
- class Layers extends Collection is defined at line 220
- Document has a layers getter at lines 616-617 returning new Layers(this.rootNode.handle, false, false)
- DocumentSnapshot (line 73), DocumentPreset (line 107), DocumentHistoryItem (line 2077), DocumentHistory (line 2109) also extend HandleObject

## Concepts
- Document class
- Layers collection
- layer access getter
- HandleObject pattern

## Files
- `/tmp/affinity-sdk/document.js`

_Importance: 3 · Confidence: 1_
