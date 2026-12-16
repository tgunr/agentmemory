---
type: CommandRun
title: Inspect macOS launch script
description: Reading lines 120-220 of script/macos/run
resource: agentmemory://observation/obs_mxostjw6_cc2d31eba5dd
tags: ["macOS build automation", "codesigning", "resource bundling", "shell scripting", "commandrun"]
timestamp: 2026-12-15T14:30:23.478500+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The user inspected the launch portion of the macOS run script to understand how the application is bundled, signed, and executed. This reveals the build-and-run workflow for the OpenWarp project on macOS.

## Facts
- The script handles plist updates and resource bundling for the macOS application.
- It conditionally prepares bundled resources, compiles icons, and handles pprof bundling if heap_usage_tracking is enabled.
- It creates a warpctrl wrapper script if warp_control_cli is enabled.
- The script performs codesigning using Apple Development certificates and specific entitlements.
- Application launch logic supports both /usr/bin/open and direct execution with tailing logs.

## Concepts
- macOS build automation
- codesigning
- resource bundling
- shell scripting

## Files
- `script/macos/run`

_Importance: 5 · Confidence: 1_
