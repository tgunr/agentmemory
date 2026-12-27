---
type: CommandRun
title: Search createTypedNode and getNodeType in nodes.js
description: Investigating node typing in affinity-sdk
resource: agentmemory://observation/obs_mujvazdw_59228982e386
tags: ["node typing", "affinity-sdk", "commandrun"]
timestamp: 2026-09-27T13:41:58.048769+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 0.9
---
# Summary

Ran grep searches in /tmp/affinity-sdk/nodes.js to locate createTypedNode call sites and any getNodeType usage. createTypedNode is invoked in five places (lines 332, 342, 355, 359, 370), while getNodeType has no matches, suggesting node type resolution happens elsewhere or via a different API name.

## Facts
- createTypedNode appears at lines 332, 342, 355, 359, 370 in nodes.js
- No matches found for NodeApi.getNodeType or getNodeType in nodes.js

## Concepts
- node typing
- affinity-sdk

## Files
- `/tmp/affinity-sdk/nodes.js`

_Importance: 3 · Confidence: 0.9_
