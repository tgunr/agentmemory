---
type: discovery
title: Hermes Agent Curator Skill Management Documentation
description: Researching skill lifecycle commands: adopt, pin, and archive
resource: agentmemory://observation/obs_murazild_748b996b83ea
tags: ["skill lifecycle management", "automated archiving", "skill pinning", "skill adoption", "Hermes curator", "discovery"]
timestamp: 2026-10-02T18:35:20.155887+00:00
source: agentmemory
session_id: 20261002_133503_36febf
importance: 6
confidence: 1
---
# Summary

Retrieved technical documentation for the Hermes Agent's curator component. This explains how to manage skill lifecycles using 'pin' to prevent deletion and 'adopt' to bring unmanaged skills under curator control.

## Facts
- The `hermes curator pin <skill>` command protects a skill from being auto-archived by the curator or deleted by the agent's `skill_manage` tool.
- The `hermes curator adopt <skill>` command hands unmanaged skills over to the curator by applying a `created_by: agent` marker.
- Adopting a skill does not reset its inactivity clock; idle adopted skills may still become stale or archived.
- Pinned skills are skipped during auto-transitions (active → stale → archived).
- The curator supports manual operations like `archive`, `prune`, `restore`, `rollback`, and `consolidate`.

## Concepts
- skill lifecycle management
- automated archiving
- skill pinning
- skill adoption
- Hermes curator

## Files
- `~/.hermes/skills/`
- `~/.hermes/skills/.archive/`

_Importance: 6 · Confidence: 1_
