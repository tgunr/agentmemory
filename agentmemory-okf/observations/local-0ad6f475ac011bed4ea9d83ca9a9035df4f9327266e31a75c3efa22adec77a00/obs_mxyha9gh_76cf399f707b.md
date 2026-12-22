---
type: discovery
title: desktop_project tool definition retrieved via tool_describe
description: Tool discovery for desktop project/workspace management
resource: agentmemory://observation/obs_mxyha9gh_76cf399f707b
tags: ["desktop project", "named workspace", "tool_describe", "discovery"]
timestamp: 2026-12-22T09:05:09.473612+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

A tool_describe call was made for the desktop_project tool, returning its full schema. The tool manages named desktop workspaces: create anchors a new project to a folder/repo without switching context, switch moves the current chat into an existing project (sidebar follows), and list enumerates all projects. This is routine tool discovery with no file system changes.

## Facts
- Tool name: desktop_project
- Supported actions: create, switch, list
- create requires: name (human name), path (repo/folder to anchor)
- switch requires: name (name/slug/id)
- list requires no additional parameters
- Switching moves the chat's workspace and sidebar follows; create does not change the active project
- Call duration: 861 ms, status: ok, no error

## Concepts
- desktop project
- named workspace
- tool_describe

_Importance: 3 · Confidence: 1_
