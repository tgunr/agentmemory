---
type: discovery
title: Inspect Desktop connection and project state architecture
description: Analyzing registry, session, and project tree structures
resource: agentmemory://observation/obs_muo3bg3y_52ad0db0c536
tags: ["nanostores", "connection registry", "state management", "SidebarProjectTree", "routing topology", "discovery"]
timestamp: 2026-09-30T12:37:21.354991+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 6
confidence: 1
---
# Summary

The command inspected the core state management files for the desktop application. It identified how connections are registered via nanostores, how session connection IDs are structured, and the data shape for projects in the sidebar tree.

## Facts
- $connectionsRegistry uses nanostores atom for managing DesktopConnectionsRegistry.
- hasRegistryTopology() checks for $connectionsRegistry non-null or existence of window.hermesDesktop.connections.list.
- connectionId is used for routing, with a format including .registry.{connectionId}.{profile}.
- SidebarProjectTree entries use 'label' for display, derived from project.name, project.id, or patch.name.
- Connection modes include 'remote' and 'local'.

## Concepts
- nanostores
- connection registry
- state management
- SidebarProjectTree
- routing topology

## Files
- `apps/desktop/src/store/connection-registry-state.ts`
- `apps/desktop/src/store/session.ts`
- `apps/desktop/src/store/projects.ts`

_Importance: 6 · Confidence: 1_
