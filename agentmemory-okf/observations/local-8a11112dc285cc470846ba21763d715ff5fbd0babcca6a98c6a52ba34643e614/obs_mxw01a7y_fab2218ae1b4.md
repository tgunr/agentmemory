---
type: CommandRun
title: Located setActiveProject implementation in projects store
description: Searched ~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts for setActiveProject
resource: agentmemory://observation/obs_mxw01a7y_fab2218ae1b4
tags: ["setActiveProject", "gateway RPC projects.set_active", "active project state atom", "proyecto activo", "commandrun"]
timestamp: 2026-12-20T15:26:44.734703+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 5
confidence: 1
---
# Summary

A grep search located the setActiveProject function in the projects store, revealing it makes a gateway RPC call to 'projects.set_active' and updates a writable atom. The function is called with error suppression at line 134, and is part of a broader project navigation flow including goToProject and session management.

## Facts
- setActiveProject is defined at line 1626-1636 as an async function taking id: null | string
- It calls gatewayRequestOn with RPC method 'projects.set_active' and projectParams
- Result updates the $activeProjectId atom with res.active_id ?? null
- Usage at line 134 calls setActiveProject(id).catch(() => undefined) with error swallowing
- Related functions include goToProject (line 151), enterProject, requestStartWorkSession, requestFreshSession
- $projectDialog atom (line 1648) manages project create/rename/add-folder dialog state

## Concepts
- setActiveProject
- gateway RPC projects.set_active
- active project state atom
- proyecto activo

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
