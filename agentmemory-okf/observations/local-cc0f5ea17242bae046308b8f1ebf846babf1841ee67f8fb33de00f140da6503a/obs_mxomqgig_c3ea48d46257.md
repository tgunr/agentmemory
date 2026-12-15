---
type: CommandRun
title: Explore workspace and home directories
description: Listing files in current workspace and project directories
resource: agentmemory://observation/obs_mxomqgig_c3ea48d46257
tags: ["filesystem exploration", "symlinks", "directory structure", "commandrun"]
timestamp: 2026-12-15T11:40:01.432616+00:00
source: agentmemory
session_id: local-cc0f5ea17242bae046308b8f1ebf846babf1841ee67f8fb33de00f140da6503a
importance: 2
confidence: 1
---
# Summary

The agent ran a series of directory listing commands to orient itself within the workspace and understand the surrounding file system structure. This provides context on where the user's primary project files and source code are located.

## Facts
- Current working directory is /Users/davec/.hermes/kanban/workspaces/t_40e732e3
- /Users/davec/projects is a symlink to /Volumes/projects
- /Users/davec/sources is a symlink to /Volumes/alpha/sources
- The projects directory contains numerous subdirectories including 3D, CNC, Multiboard, Software, and VCarve

## Concepts
- filesystem exploration
- symlinks
- directory structure

## Files
- `/Users/davec/projects`
- `/Users/davec/sources`

_Importance: 2 · Confidence: 1_
