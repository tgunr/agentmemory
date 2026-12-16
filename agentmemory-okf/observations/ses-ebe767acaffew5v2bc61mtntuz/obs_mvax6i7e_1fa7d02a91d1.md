---
type: CommandRun
title: List iOS Simulator Application Support directories
description: Searching for application data containers in CoreSimulator
resource: agentmemory://observation/obs_mvax6i7e_1fa7d02a91d1
tags: ["iOS Simulator", "CoreSimulator", "Application Support directory", "Data Containers", "commandrun"]
timestamp: 2026-10-16T12:04:15.144Z
source: agentmemory
session_id: ses_ebe767acaffeW5v2Bc61MtntuZ
importance: 3
confidence: 0.9
---
# Summary

The user is attempting to locate the 'Application Support' directories for various iOS simulators. This is likely a step to find where an app's persistent data or configuration files are stored during testing.

## Facts
- Command executed: ls -d ~/Library/Developer/CoreSimulator/Devices/*/data/Containers/Data/Application/*/Library/Application\\ Support/ 2>/dev/null | head -50
- Targeting iOS Simulator data containers

## Concepts
- iOS Simulator
- CoreSimulator
- Application Support directory
- Data Containers

## Files
- `~/Library/Developer/CoreSimulator/Devices/`

_Importance: 3 · Confidence: 0.9_
