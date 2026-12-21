---
type: CommandRun
title: Inspected getNodeChildrenRecursive and Node class in nodes.js
description: Explored /tmp/affinity-sdk/nodes.js to understand child traversal and Node properties
resource: agentmemory://observation/obs_mujvncd0_e1fe225b313b
tags: ["generator function", "recursive tree traversal", "Node class properties", "commandrun"]
timestamp: 2026-09-27T13:51:34.736815+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

Ran grep and sed to locate and view getNodeChildrenRecursive in nodes.js, then used Python to check whether Node defines a 'name' property. The function is a recursive generator for tree traversal, but sed failed due to Windows-style line endings. The Node class contains userDescription but lacks a name accessor/property.

## Facts
- getNodeChildrenRecursive is a generator function (function*) defined at line 347 in nodes.js, recursively yielding child nodes via childNodeHandle
- sed command failed with "invalid command code" because nodes.js uses CRLF line endings, breaking the ,+14p range expression
- Node class has userDescription property but no 'name' property in its class body; regex search for 'get name()' returned False

## Concepts
- generator function
- recursive tree traversal
- Node class properties

## Files
- `/tmp/affinity-sdk/nodes.js`

_Importance: 3 · Confidence: 1_
