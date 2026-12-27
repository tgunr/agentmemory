---
type: CommandRun
title: Enable AGENTMEMORY_AUTO_COMPRESS in .env
description: Updated ~/.agentmemory/.env and verified the setting
resource: agentmemory://observation/obs_mwups9q9_d2e8d124a394
tags: ["environment configuration", "auto-compress", "agentmemory settings", "commandrun"]
timestamp: 2026-11-24T13:12:19.521187+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 5
confidence: 1
---
# Summary

A sed command updated the AGENTMEMORY_AUTO_COMPRESS setting in ~/.agentmemory/.env to true, and grep confirmed the change was applied successfully.

## Facts
- Used sed -i.bak to replace the AGENTMEMORY_AUTO_COMPRESS line in ~/.agentmemory/.env
- Set AGENTMEMORY_AUTO_COMPRESS=true
- Verified with grep: output was AGENTMEMORY_AUTO_COMPRESS=true
- Exit code 0, no error

## Concepts
- environment configuration
- auto-compress
- agentmemory settings

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
