---
type: file_edit
title: Disable automatic memory compression in agentmemory config
description: Updated ~/.agentmemory/.env and created a backup
resource: agentmemory://observation/obs_mwupgtxb_20e2e178224d
tags: ["agentmemory configuration", "environment variables", "memory compression", "file_edit"]
timestamp: 2026-11-24T13:03:25.823902+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

The terminal command edited the agentmemory environment file to disable automatic compression, while preserving the original configuration as ~/.agentmemory/.env.bak. This changes memory behavior so observations are no longer auto-compressed.

## Facts
- Set AGENTMEMORY_AUTO_COMPRESS=false in ~/.agentmemory/.env
- Created backup at ~/.agentmemory/.env.bak
- Command completed successfully with exit code 0

## Concepts
- agentmemory configuration
- environment variables
- memory compression

## Files
- `~/.agentmemory/.env`
- `~/.agentmemory/.env.bak`

_Importance: 4 · Confidence: 1_
