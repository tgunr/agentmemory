---
type: discovery
title: Described desktop_project tool for managing named workspaces
description: tool_describe returned schema for desktop_project workspace management tool
resource: agentmemory://observation/obs_mwz7s7vd_9b859445ece7
tags: ["desktop_project tool", "named workspaces", "project switching", "workspace anchoring", "tool schema discovery", "discovery"]
timestamp: 2026-11-27T16:47:14.905021+00:00
source: agentmemory
session_id: local-a1c8daa656ac76f7d4002dc0f4c350fa2cc704db0891fa8482711b69ef0eac5c
importance: 3
confidence: 1
---
# Summary

The agent inspected the desktop_project tool schema, learning that it manages named desktop Projects/workspaces via create, switch, and list actions. This matters because switching chats between projects should use this tool rather than `cd`, and creating a project can anchor a chat to a specific repo/folder.

## Facts
- tool_describe call succeeded (status ok, 694ms) for tool name "desktop_project".
- desktop_project creates or switches desktop Projects (named workspaces); create switches the current chat into the project and can anchor it to a repo/folder path, moving the chat's workspace and sidebar.
- switch moves the chat into an existing project by name/slug/id and is described as the intentional way to move a session, not `cd`.
- list returns all projects plus which project the current chat is in.
- Parameters: action (required, enum: create, switch, list), name (create: human name; switch: name/slug/id), path (create: repo/folder to anchor to).

## Concepts
- desktop_project tool
- named workspaces
- project switching
- workspace anchoring
- tool schema discovery

_Importance: 3 · Confidence: 1_
