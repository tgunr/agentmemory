---
type: discovery
title: Discovered desktop_project tool schema
description: tool_describe returned capabilities for desktop_project workspace tool
resource: agentmemory://observation/obs_mwz8ow6w_224ca83afee2
tags: ["desktop projects", "workspace management", "tool schema discovery", "discovery"]
timestamp: 2026-11-27T17:12:39.416803+00:00
source: agentmemory
session_id: local-76aef2755ee900d45601e498e6a8f99baa2a7c7604bc7456ecb80e31e919b6fc
importance: 3
confidence: 1
---
# Summary

The agent invoked tool_describe to inspect the desktop_project tool. It learned that desktop_project manages named desktop workspace projects, allowing a chat to be created/switched to a project anchored at a filesystem path, or switched to an existing project by identifier. This is the intentional session-movement mechanism, distinct from cd.

## Facts
- Tool name: desktop_project
- Supported actions: create, switch, list
- create anchors a chat to a repo/folder path and switches the session into it
- switch moves a chat into an existing project by name, slug, or id
- list shows all projects and the current active project
- Required parameter: action (enum: create, switch, list)
- Optional parameters: name, path
- Call status: ok, no error, duration 430ms

## Concepts
- desktop projects
- workspace management
- tool schema discovery

_Importance: 3 · Confidence: 1_
