---
type: file_edit
title: Update hermes-cron documentation
description: Patching troubleshooting guide for mDNS/OpenDirectory stalls
resource: agentmemory://observation/obs_mxo800er_113f9f7095ee
tags: ["mDNS/OpenDirectory stall", "macOS troubleshooting", "DNS resolver hang", "headless local mail store", "file_edit"]
timestamp: 2026-12-15T04:47:32.883001+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The 'hermes-cron' skill documentation was updated to include specific troubleshooting steps for macOS name-service/launchd hangs. This ensures the agent can provide actionable advice when network-related commands stall due to local resolver issues.

## Facts
- Added documentation for diagnosing local resolver stalls (mDNS/OpenDirectory) on macOS.
- Identified symptoms: hanging commands like `dig`, `scutil`, `curl`, and `launchctl` vs. working commands like `ls` and `ping <ip>`.
- Provided workaround: suggest user reboot or manually HUP mDNSResponder; job should fall back to headless local mail store.
- Lint warnings noted: prose uses `grep` and `ls` instead of Hermes-native tool names.

## Concepts
- mDNS/OpenDirectory stall
- macOS troubleshooting
- DNS resolver hang
- headless local mail store

## Files
- `hermes-cron`

_Importance: 5 · Confidence: 1_
