---
type: CommandRun
title: Inspect LaunchServices and Pasteboard for Categorize Panel
description: Investigating the registration and menu item details of a specific workflow
resource: agentmemory://observation/obs_mxormnx9_66bc5f988f9e
tags: ["macOS LaunchServices", "AppleScript Workflow", "pbs (Pasteboard Services)", "NSBundlePath", "commandrun"]
timestamp: 2026-12-15T13:57:02.493622+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 4
confidence: 1
---
# Summary

The agent executed a complex command using lsregister and pbs to dump system registration details. This was done to identify the exact location and service registration properties of the 'Categorize Panel' workflow.

## Facts
- The workflow "Categorize Panel.workflow" is located at /Users/davec/Library/Services/Categorize Panel.workflow
- The workflow is registered as a service via LaunchServices
- The menu item name is "Categorize Panel" with the message "runWorkflowAsService"

## Concepts
- macOS LaunchServices
- AppleScript Workflow
- pbs (Pasteboard Services)
- NSBundlePath

## Files
- `/Users/davec/Library/Services/Categorize Panel.workflow`

_Importance: 4 · Confidence: 1_
