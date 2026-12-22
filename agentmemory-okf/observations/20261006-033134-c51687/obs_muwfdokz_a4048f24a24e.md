---
type: CommandRun
title: Failed desktop project creation due to missing name
description: post_tool_call hook captured desktop_project tool error
resource: agentmemory://observation/obs_muwfdokz_a4048f24a24e
tags: ["desktop project creation", "required field validation", "tool call error", "commandrun"]
timestamp: 2026-10-06T08:37:10.448195+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 3
confidence: 1
---
# Summary

A post_tool_call hook recorded a failed attempt to create a desktop project at /Users/davec/Desktop/DXF/imgtagplus using the desktop_project tool with action "create". The operation failed because a required "name" field was missing from the input, returning error "name is required" with success set to false. This indicates the create action requires an explicit name parameter beyond just the path.

## Facts
- Tool: desktop_project
- Action: create
- Path: /Users/davec/Desktop/DXF/imgtagplus
- Error returned: name is required
- Success: false

## Concepts
- desktop project creation
- required field validation
- tool call error

## Files
- `/Users/davec/Desktop/DXF/imgtagplus`

_Importance: 3 · Confidence: 1_
