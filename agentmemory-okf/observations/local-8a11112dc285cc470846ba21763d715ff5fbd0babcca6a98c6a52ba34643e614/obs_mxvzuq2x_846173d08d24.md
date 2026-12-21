---
type: discovery
title: desktop_project tool schema retrieved via tool_describe
description: tool_describe call for names=["desktop_project"] returned ok in 1058ms
resource: agentmemory://observation/obs_mxvzuq2x_846173d08d24
tags: ["desktop projects", "workspace management", "tool schema discovery", "discovery"]
timestamp: 2026-12-20T15:21:38.697652+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 2
confidence: 1
---
# Summary

The tool_describe hook returned the full parameter schema for the desktop_project tool, which manages named desktop workspaces. The tool lets a session create a project anchored to a folder, switch the chat's workspace into an existing project (the intended session-move mechanism), or list all projects with the active one marked. This is a capability-discovery observation with no file or code changes.

## Facts
- desktop_project tool supports actions: create, switch, list
- create: makes a project with a human name, optionally anchored to a repo/folder via path
- switch: moves the chat into an existing project by name, slug, or id; sidebar follows
- list: returns all projects and indicates which one the chat is currently in
- tool_describe completed successfully (status ok, duration 1058ms, no error)

## Concepts
- desktop projects
- workspace management
- tool schema discovery

_Importance: 2 · Confidence: 1_
