---
type: file_edit
title: Failed patch on kilo-usage-api.md due to string mismatch
description: Tool: patch — old_string did not match file content
resource: agentmemory://observation/obs_munyo50w_e26c931e688e
tags: ["patch string replacement", "file editing", "launchd LaunchAgent", "hermes-agent", "kilo_usage", "file_edit"]
timestamp: 2026-09-30T10:27:15.437429+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 4
confidence: 1
---
# Summary

A patch operation attempted to update documentation about the Kilo usage collector and menu bar app but failed because the old_string did not exactly match the file's current content. The error returned shows the actual surrounding lines, revealing differences in formatting (e.g., last_activity_at vs leases arrow, line wrapping) that prevented the match. No file changes were made.

## Facts
- File path: /Users/davec/.hermes/skills/research/provider-catalogs/references/kilo-usage-api.md
- Patch failed: Could not find a match for old_string in the file
- Actual file shows Collector writes kilo_usage_status.txt and kilo_usage_status.json; Hermes cron every 5m with no_agent: true
- Actual file also documents Display via KiloUsageBar Swift NSStatusItem with LaunchAgent com.davec.kilousagebar.plist
- Attempted new_string included launchd disable fix (launchctl enable gui/$(id -u)) and TUI segment note since f591ff4500

## Concepts
- patch string replacement
- file editing
- launchd LaunchAgent
- hermes-agent
- kilo_usage

## Files
- `/Users/davec/.hermes/skills/research/provider-catalogs/references/kilo-usage-api.md`

_Importance: 4 · Confidence: 1_
