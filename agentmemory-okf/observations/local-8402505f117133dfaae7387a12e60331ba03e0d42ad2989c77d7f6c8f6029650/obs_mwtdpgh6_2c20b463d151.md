---
type: file_edit
title: AgentMemory Integration Patch Applied
description: Version-dependent compression retry endpoints updated
resource: agentmemory://observation/obs_mwtdpgh6_2c20b463d151
tags: ["agentmemory-hermes-integration", "file_edit"]
timestamp: 2026-11-23T14:46:26.727949+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

A patch was applied to the AgentMemory integration to handle version-dependent compression retry endpoints. The update distinguishes between v0.9.27 and later versions, with v0.9.32+ supporting sequential retries of LLM-compressed raw observations. The change ensures compatibility with different agent memory versions while maintaining recovery options for uncompressed data.

## Facts
- Operation type: patch
- Target: agentmemory-hermes-integration
- File path: null
- Success: true

## Concepts
- agentmemory-hermes-integration

## Files
- `skill_manage/tool_call`

_Importance: 4 · Confidence: 1_
