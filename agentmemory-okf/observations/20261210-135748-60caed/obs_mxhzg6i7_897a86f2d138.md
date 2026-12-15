---
type: discovery
title: Discover desktop_project tool capabilities
description: Tool inspection via tool_describe
resource: agentmemory://observation/obs_mxhzg6i7_897a86f2d138
tags: ["workspace management", "project orchestration", "context anchoring", "discovery"]
timestamp: 2026-12-10T20:01:33.679376+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 4
confidence: 1
---
# Summary

The agent inspected the `desktop_project` tool to understand how to manage workspace environments. This allows the agent to organize chat sessions into specific project contexts and anchor them to filesystem paths.

## Facts
- The tool `desktop_project` manages named workspaces (Projects).
- Supported actions are 'create', 'switch', and 'list'.
- 'create' requires a human name and an optional path to anchor the workspace to a repository/folder.
- 'switch' moves the current chat session into an existing project by name, slug, or ID.

## Concepts
- workspace management
- project orchestration
- context anchoring

_Importance: 4 · Confidence: 1_
