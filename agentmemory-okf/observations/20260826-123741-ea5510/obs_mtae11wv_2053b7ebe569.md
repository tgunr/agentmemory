---
type: Error
title: Memory replace failed: content required
description: post_tool_call memory replace to user target
resource: agentmemory://observation/obs_mtae11wv_2053b7ebe569
tags: ["memory tool error", "replace action", "error"]
timestamp: 2026-08-26T17:48:43.373210+00:00
source: agentmemory
session_id: 20260826_123741_ea5510
importance: 3
confidence: 1
---
# Summary

A memory replace operation targeting user memory failed because the required "content" parameter was missing. The intended update would have added 3D printing workflow details (PrusaSlicer, STL modification, epoxy molds/resin) and refined existing environment notes (Mac + Linux/pve.local, class-level skill names, SillyTavern+Ollama roleplay profile 'jo', FAL images, slash command dispatch behavior). No memory changes were applied.

## Facts
- Tool action "replace" returned error: "content is required for 'replace' action."
- Operation targeted "user" memory with old_text and new_text provided
- new_text intended to add 3D printing details (PrusaSlicer, epoxy molds/resin) and remove "MCP router" from prior memory
- Memory content was not updated due to missing required "content" field

## Concepts
- memory tool error
- replace action

_Importance: 3 · Confidence: 1_
