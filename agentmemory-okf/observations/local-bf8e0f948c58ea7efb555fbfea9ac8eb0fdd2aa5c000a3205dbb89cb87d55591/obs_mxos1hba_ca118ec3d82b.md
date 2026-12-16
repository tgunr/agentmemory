---
type: Error
title: Terminal command blocked by security policy
description: Attempted execution of osascript via terminal
resource: agentmemory://observation/obs_mxos1hba_ca118ec3d82b
tags: ["AppleScript", "JXA (JavaScript for Automation)", "osascript", "security policy", "CoreGraphics", "error"]
timestamp: 2026-12-15T14:08:33.766849+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The agent attempted to use AppleScript (via osascript) to list active windows and filter for specific security-related processes. The execution was blocked by the system's security policy because the command was initiated by an automated agent rather than a user.

## Facts
- Command used osascript with JXA (JavaScript for Automation) to query window list information via CoreGraphics
- The command was blocked because osascript is flagged as dangerous in single-query mode
- Error indicates that single-query mode requires explicit user approval or config change to allow such commands

## Concepts
- AppleScript
- JXA (JavaScript for Automation)
- osascript
- security policy
- CoreGraphics

_Importance: 5 · Confidence: 1_
