---
type: CommandRun
title: Inspected getNodeChildrenRecursive in nodes.js
description: grep and sed on /tmp/affinity-sdk/nodes.js
resource: agentmemory://observation/obs_mujvatxx_b4911df097d6
tags: ["generator functions", "tree traversal", "NodeApi", "recursive iteration", "createTypedNode", "commandrun"]
timestamp: 2026-09-27T13:41:50.995200+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 4
confidence: 1
---
# Summary

A terminal command inspected /tmp/affinity-sdk/nodes.js to locate the getNodeChildrenRecursive implementation. The output confirmed generator-based tree traversal functions (getNodeChildren, getNodeChildrenRecursive, getNodeSiblings) that wrap NodeApi calls and emit typed node objects, with recursive reverse-order iteration support.

## Facts
- getNodeChildrenRecursive is a generator function at line 347 of /tmp/affinity-sdk/nodes.js
- getNodeChildren is exported via module.exports at line 9837
- getNodeChildrenRecursive supports forward and reverse depth-first traversal using NodeApi.getFirstChild/getLastChild and NodeApi.getNextSibling/getPreviousSibling
- Reverse traversal recursively yields children before yielding the current node; forward traversal yields the current node before recursing
- Each node is wrapped with createTypedNode(childNodeHandle) before yielding
- The function is invoked at line 412 with arguments (rootNodeHandle, childType, reversed)
- Sibling traversal is handled by a separate getNodeSiblings generator

## Concepts
- generator functions
- tree traversal
- NodeApi
- recursive iteration
- createTypedNode

## Files
- `/tmp/affinity-sdk/nodes.js`

_Importance: 4 · Confidence: 1_
