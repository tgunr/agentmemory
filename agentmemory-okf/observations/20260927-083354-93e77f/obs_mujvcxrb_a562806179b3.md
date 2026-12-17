---
type: CommandRun
title: Code exploration of nodes, selections, and test styles
description: Investigating DOM-like structures and selection factory methods in affinity-sdk
resource: agentmemory://observation/obs_mujvcxrb_a562806179b3
tags: ["DOM-like tree structure", "Static factory methods", "Command pattern", "Node children accessor", "commandrun"]
timestamp: 2026-09-27T13:43:29.251995+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

The user ran targeted grep and sed commands to inspect the implementation details of node children accessors, the various signatures for Selection creation, and the coding style/imports used in use-case tests. This helps map out the relationship between nodes, selections, and the command pattern in the SDK.

## Facts
- nodes.js contains a getter for 'children' at line 498
- selections.js has multiple static 'create' methods, including 'create(document, items, removeNested)' at line 233
- tests/useCases.js uses 'use strict' and imports various modules including nodes.js, commands.js, and selections.js

## Concepts
- DOM-like tree structure
- Static factory methods
- Command pattern
- Node children accessor

## Files
- `/tmp/affinity-sdk/nodes.js`
- `/tmp/affinity-sdk/selections.js`
- `/tmp/affinity-sdk/tests/useCases.js`

_Importance: 3 · Confidence: 1_
