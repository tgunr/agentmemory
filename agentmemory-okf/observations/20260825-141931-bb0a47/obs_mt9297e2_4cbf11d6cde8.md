---
type: file_edit
title: Update local model provider ports in SKILL.md
description: Changing port mapping for 14B and 27B models
resource: agentmemory://observation/obs_mt9297e2_4cbf11d6cde8
tags: ["port configuration", "local model providers", "documentation update", "file_edit"]
timestamp: 2026-08-25T19:31:22.149003+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 3
confidence: 1
---
# Summary

The documentation for local model providers was updated to standardize the port usage to :8000 for both 14B and 27B models. This ensures consistency in the SKILL documentation regarding model access ports.

## Facts
- Changed 14B model port from :8080 to :8000
- Changed 27B model port from :8083 to :8000
- The documentation notes that only one model should run at a time on 32GB Macs

## Concepts
- port configuration
- local model providers
- documentation update

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/SKILL.md`

_Importance: 3 · Confidence: 1_
