---
type: discovery
title: Tool Discovery: desktop_project
description: Investigating workspace and project management capabilities
resource: agentmemory://observation/obs_mwz8aquf_fa8bc943e754
tags: ["workspace management", "desktop projects", "context switching", "discovery"]
timestamp: 2026-11-27T17:01:39.303895+00:00
source: agentmemory
session_id: local-2f0d44e6fb4f992bacc38fe53d9b57daa063e4b9a9e065c0147c16946442d594
importance: 3
confidence: 1
---
# Summary

The agent queried the available tools and discovered the `desktop_project` utility. This tool provides mechanism for managing context-specific workspaces by creating or switching between desktop projects.

## Facts
- The tool `desktop_project` allows for managing named workspaces (Projects).
- Actions supported: `create` (with path anchor), `switch` (by name/slug/id), and `list`.
- `create` anchors a project to a specific repository or folder path.
- `switch` is the intended method for moving a chat session into an existing project.

## Concepts
- workspace management
- desktop projects
- context switching

_Importance: 3 · Confidence: 1_
