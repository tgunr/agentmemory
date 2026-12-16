---
type: Error
title: skill_manage: write_file failed due to missing file_path
description: Attempt to create agentmemory-hermes-integration skill failed
resource: agentmemory://observation/obs_mtsw2wqo_1f56d0f855ef
tags: ["skill management", "AgentMemory", "Hermes Agent", "MCP testing", "error"]
timestamp: 2026-09-08T16:33:54.236600+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 3
confidence: 1
---
# Summary

An attempt to write a new skill document for 'agentmemory-hermes-integration' failed because the tool call omitted the required file path. This resulted in a batch abort and no changes were persisted.

## Facts
- The write_file operation in skill_manage was missing the mandatory 'file_path' parameter.
- The operation was aborted and all touched skills were rolled back.
- The intended content contained troubleshooting commands for AgentMemory and Hermes integration.

## Concepts
- skill management
- AgentMemory
- Hermes Agent
- MCP testing

_Importance: 3 · Confidence: 1_
