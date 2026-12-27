---
type: CommandRun
title: Explored ~/.hermes kanban directory structure
description: Located kanban data root and related skills/plugins
resource: agentmemory://observation/obs_muqmh255_b998cfe5870a
tags: ["kanban", "directory exploration", "commandrun"]
timestamp: 2026-10-02T07:09:08.246928+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 2
confidence: 1
---
# Summary

A directory listing and find command located the kanban data root at ~/.hermes/kanban and enumerated related skills/plugins under hermes-agent. The kanban root contains boards, attachments, logs, workspaces, and a dispatcher lock, indicating an active kanban system.

## Facts
- ~/.hermes/kanban exists with boards/, attachments/, logs/, workspaces/ subdirectories and a .dispatcher.lock file
- Kanban-related code found in hermes-agent/plugins/kanban, optional-skills/creative/kanban-video-orchestrator, skills/devops/kanban-worker, skills/devops/kanban-orchestrator, skills/rare/kanban
- Exit code 0, no errors

## Concepts
- kanban
- directory exploration

## Files
- `~/.hermes/kanban`

_Importance: 2 · Confidence: 1_
