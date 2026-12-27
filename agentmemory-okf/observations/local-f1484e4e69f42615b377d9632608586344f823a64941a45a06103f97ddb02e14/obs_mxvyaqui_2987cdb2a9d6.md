---
type: file_edit
title: Memory updated: Hermes topology, AgentMemory, launchctl notes
description: Applied 3 operations to persistent memory; now at 99% capacity
resource: agentmemory://observation/obs_mxvyaqui_2987cdb2a9d6
tags: ["AgentMemory", "Hermes topology", "launchctl headless bootstrap", "memory capacity management", "file_edit"]
timestamp: 2026-12-20T14:38:06.954918+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 6
confidence: 1
---
# Summary

Three memory operations were applied: the Hermes 2-Mac topology entry was expanded to document the consolidated AgentMemory setup (single instance on pve, ssh tunnel from mini), an obsolete profile-consolidation entry was removed to free space, and the launchctl headless-bootstrap note was condensed. Memory is now at 99% capacity.

## Facts
- Entry 1 patched: added AgentMemory single-instance detail — pve 10.1.2.1:3111, viewer :3113, systemd mcp-agentmemory.service; mini reaches via ssh tunnel LaunchAgent com.davec.agentmemory-tunnel (127.0.0.1:3111→pve.local:3111); mini's local iii engine retired
- Entry 2 removed: profiles consolidated 2026-12-14 note (active = default + systems; retired profiles moved to ~/.hermes/_retired/*)
- Entry 3 patched: condensed macOS launchctl guidance — gui domain absent without GUI login, use `launchctl bootstrap user/$(id -u)`, kill manual daemons first
- Memory usage now 99% (4,085/4,096 chars), 16 entries

## Concepts
- AgentMemory
- Hermes topology
- launchctl headless bootstrap
- memory capacity management

## Files
- `memory`

_Importance: 6 · Confidence: 1_
