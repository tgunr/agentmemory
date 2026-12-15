---
type: CommandRun
title: Investigate LaunchControl crashes and logs
description: Analyzing Info.plist, diagnostic reports, and system logs
resource: agentmemory://observation/obs_mxoi8wap_fbd25d183507
tags: ["macOS diagnostic reports", "IPS files", "XPC connections", "LaunchServices bundle registration", "CoreFoundation preferences", "commandrun"]
timestamp: 2026-12-15T09:34:23.617277+00:00
source: agentmemory
session_id: local-5fcce7e842c085b362ccc740446afedc5fa20442b2f2a3fb0c1b60c8f35e5868
importance: 5
confidence: 1
---
# Summary

The user ran a diagnostic command to inspect LaunchControl's configuration and recent stability. The presence of multiple IPS files suggests recent crashes, and logs show repeated bundle re-registration attempts.

## Facts
- Two recent IPS diagnostic reports found for LaunchControl: LaunchControl-2026-12-15-033252.ips and LaunchControl-2026-12-15-033245.ips.
- System logs show LaunchControl loading preferences from User and System CFPrefsD around 03:32:51.
- Logs indicate bundle registration issues: "bundle 0xc990 being forced to re-register".
- XPC connection activity observed for com.apple.ViewBridgeAuxiliary.

## Concepts
- macOS diagnostic reports
- IPS files
- XPC connections
- LaunchServices bundle registration
- CoreFoundation preferences

## Files
- `/Applications/LaunchControl.app/Contents/Info.plist`
- `~/Library/Logs/DiagnosticReports/LaunchControl-2026-12-15-033252.ips`
- `~/Library/Logs/DiagnosticReports/LaunchControl-2026-12-15-033245.ips`

_Importance: 5 · Confidence: 1_
