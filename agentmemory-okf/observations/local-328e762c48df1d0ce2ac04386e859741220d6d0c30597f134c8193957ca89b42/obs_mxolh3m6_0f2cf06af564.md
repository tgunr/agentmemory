---
type: CommandRun
title: Inspect cvmsCompAgent launch agents and services
description: Checking macOS launch agent configuration and running services
resource: agentmemory://observation/obs_mxolh3m6_0f2cf06af564
tags: ["macOS launch agents", "launchctl", "plist configuration", "OpenGLES", "commandrun"]
timestamp: 2026-12-15T11:04:45.198693+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 3
confidence: 1
---
# Summary

The user executed a command to inspect the existence and configuration of cvmsCompAgent launch agents. The results show the agent is active in the system library and several variants are currently loaded via launchctl.

## Facts
- /System/Library/LaunchAgents/com.apple.cvmsCompAgent_arm64.plist exists
- The plist uses /System/Library/Frameworks/OpenGLES.framework/CVMCompiler as ProgramArguments
- Multiple cvmsCompAgent instances (arm64 and x86_64) are listed in launchctl
- The agent runs under the 'mobile' UserName

## Concepts
- macOS launch agents
- launchctl
- plist configuration
- OpenGLES

## Files
- `/System/Library/LaunchAgents/com.apple.cvmsCompAgent_arm64.plist`

_Importance: 3 · Confidence: 1_
