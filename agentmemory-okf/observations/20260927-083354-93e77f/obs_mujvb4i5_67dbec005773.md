---
type: CommandRun
title: Inspected createTypedNode and Node toStringTag in nodes.js
description: /tmp/affinity-sdk source code exploration
resource: agentmemory://observation/obs_mujvb4i5_67dbec005773
tags: ["JavaScript Symbol.toStringTag getter", "Node factory pattern", "commandrun"]
timestamp: 2026-09-27T13:42:04.682608+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

Ran an awk/sed/grep pipeline against /tmp/affinity-sdk/nodes.js to inspect the createTypedNode factory function and locate name/label/toStringTag property definitions on Node. The output confirms createTypedNode is a thin wrapper around nodeFactory.create, and that Node exposes a Symbol.toStringTag getter.

## Facts
- createTypedNode(handle) simply delegates to nodeFactory.create(handle)
- Node class defines a getter for Symbol.toStringTag at line ~429 of nodes.js
- Command searched lines 424-560 for name/label/toStringTag references

## Concepts
- JavaScript Symbol.toStringTag getter
- Node factory pattern

## Files
- `/tmp/affinity-sdk/nodes.js`

_Importance: 3 · Confidence: 1_
