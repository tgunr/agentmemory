---
type: Error
title: Memory tool rejected invalid target 'agentmemory'
description: 
resource: agentmemory://observation/obs_mtsvmmmn_5284b02d6de8
tags: ["memory target validation", "agentmemory", "error"]
timestamp: 2026-09-08T16:21:14.594947+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 1
confidence: 1
---
# Summary

A memory tool call using target 'agentmemory' failed because that target is not accepted. No memory operation succeeded, and the tool indicates the valid targets are 'memory' or 'user'.

## Facts
- Tool call specified target 'agentmemory'.
- Response returned success false with error: Invalid memory target 'agentmemory'. Use 'memory' or 'user'.
- Valid memory targets are 'memory' and 'user'.

## Concepts
- memory target validation
- agentmemory

_Importance: 1 · Confidence: 1_
