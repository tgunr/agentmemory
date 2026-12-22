---
type: discovery
title: Kilo usage bar LaunchAgent and status files found
description: macOS user environment check for kilo usage tracking
resource: agentmemory://observation/obs_munya45y_65d8912fec10
tags: ["macOS LaunchAgent", "kilo usage tracking", "menubar credit display", "discovery"]
timestamp: 2026-09-30T10:16:21.139877+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 4
confidence: 1
---
# Summary

Inspected the user's macOS LaunchAgents, launchctl list, and Hermes status files to locate Kilo usage tracking configuration. Found a Kilo usage bar plist and status files reporting $198.37 in Kilo credits, though the agent does not appear to be currently loaded in launchctl.

## Facts
- LaunchAgent plist exists at ~/Library/LaunchAgents/com.davec.kilousagebar.plist (601 bytes, dated Sep 4 09:22)
- ~/.hermes/scripts/kilo_usage_status.json contains session_id 20260930_044653_66ee9d, model kilo-auto/efficient, provider kilocode, provider_label Kilo, url https://app.kilo.ai/credits, display "Kilo $198.37", updated_at 1790763109.721045
- ~/.hermes/scripts/kilo_usage_status.txt contains "Kilo $198.37"
- launchctl list shows only Apple usage agents (seedusaged, UsageTrackingAgent), not the Kilo agent
- grep confirms com.davec.kilousagebar.plist is the only kilo-related LaunchAgent plist

## Concepts
- macOS LaunchAgent
- kilo usage tracking
- menubar credit display

## Files
- `/Users/davec/Library/LaunchAgents/com.davec.kilousagebar.plist`
- `~/.hermes/scripts/kilo_usage_status.json`
- `~/.hermes/scripts/kilo_usage_status.txt`

_Importance: 4 · Confidence: 1_
