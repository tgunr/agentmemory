---
type: CommandRun
title: Search for Keystone launch agents and software update size
description: Investigating Google/Chromium Keystone processes and disk usage
resource: agentmemory://observation/obs_mxoldyx6_5f0bf050b708
tags: ["macOS LaunchAgents", "macOS LaunchDaemons", "Google Keystone", "Software Update mechanism", "commandrun"]
timestamp: 2026-12-15T11:02:19.146458+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 3
confidence: 1
---
# Summary

The user executed a find command to locate all 'keystone' related launch agents and daemons across system and user directories. Additionally, the disk usage of the GoogleSoftwareUpdate folder was checked to assess its footprint.

## Facts
- Found multiple Keystone launch agents in /Library/LaunchAgents, /Library/LaunchDaemons, and user Library/LaunchAgents
- Identified Google and Chromium specific Keystone plists
- GoogleSoftwareUpdate directory occupies approximately 14MB

## Concepts
- macOS LaunchAgents
- macOS LaunchDaemons
- Google Keystone
- Software Update mechanism

## Files
- `/Library/LaunchAgents/com.google.keystone.agent.plist`
- `/Library/LaunchAgents/com.google.keystone.xpcservice.plist`
- `/Library/LaunchAgents/org.chromium.keystone.agent.plist`
- `/Library/LaunchAgents/org.chromium.keystone.xpcservice.plist`
- `/Library/LaunchDaemons/com.google.keystone.daemon.plist`
- `/Users/davec/Library/LaunchAgents/com.google.keystone.agent.plist`
- `/Users/davec/Library/LaunchAgents/com.google.keystone.xpcservice.plist`

_Importance: 3 · Confidence: 1_
