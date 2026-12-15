---
type: CommandRun
title: Environment Discovery: Calendar Utilities
description: Checking for calendar and icalBuddy command-line tools
resource: agentmemory://observation/obs_mto5xzua_54b961b6db0c
tags: ["command discovery", "CLI environment", "calendar utility", "commandrun"]
timestamp: 2026-09-05T09:11:10.255790+00:00
source: agentmemory
session_id: cron_d83aeb5238b5_20260905_041052
importance: 2
confidence: 1
---
# Summary

The agent attempted to locate calendar-related CLI tools to check for upcoming events. While the standard 'calendar' utility was found, 'icalBuddy' was missing, and the 'calendar' command requires specific flags to list events.

## Facts
- /usr/bin/calendar exists on the system
- icalBuddy is not installed or not in PATH
- calendar utility exists but returned usage help instead of a list

## Concepts
- command discovery
- CLI environment
- calendar utility

_Importance: 2 · Confidence: 1_
