---
type: discovery
title: desktop_project tool schema retrieved
description: Tool describe call returned parameters for desktop_project workspace management
resource: agentmemory://observation/obs_muwfes4v_65ab9d8bf98e
tags: ["desktop project workspace management", "tool schema discovery", "session anchoring", "discovery"]
timestamp: 2026-10-06T08:38:01.708300+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 2
confidence: 1
---
# Summary

A tool_describe call was made for desktop_project, revealing its schema for creating, switching, and listing named desktop workspaces. The create action anchors the chat to a specified path, switching moves the session between projects, and list enumerates all projects. This is workspace/session management functionality.

## Facts
- Tool name: desktop_project
- Actions: create, switch, list
- create: anchors chat to a repo/folder path, moves workspace and sidebar
- switch: moves chat into existing project by name/slug/id
- list: returns all projects and current project
- Parameters: action (required), name (optional), path (optional)

## Concepts
- desktop project workspace management
- tool schema discovery
- session anchoring

## Files
- `desktop_project`

_Importance: 2 · Confidence: 1_
