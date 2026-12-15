---
type: CommandRun
title: System Environment and LaunchControl Diagnostics
description: Checking macOS version, app installation, and recent crash reports
resource: agentmemory://observation/obs_mxoi8icu_0cebc3cf1f93
tags: ["macOS diagnostics", "crash report analysis", "process monitoring", "LaunchControl", "commandrun"]
timestamp: 2026-12-15T09:34:05.550465+00:00
source: agentmemory
session_id: local-5fcce7e842c085b362ccc740446afedc5fa20442b2f2a3fb0c1b60c8f35e5868
importance: 3
confidence: 1
---
# Summary

The user executed a diagnostic command sequence to inspect the system environment and LaunchControl application status. The output reveals the application is installed but not currently running, and identifies recent crash logs (.ips files) from earlier today.

## Facts
- Hostname: Mini.local
- macOS Version: 27.0 (Build 26A428)
- LaunchControl App Version: 2.10.4
- LaunchControl is currently not running (pgrep failed)
- Two recent crash reports found in ~/Library/Logs/DiagnosticReports/ (2026-12-15 03:32)

## Concepts
- macOS diagnostics
- crash report analysis
- process monitoring
- LaunchControl

## Files
- `/Applications/LaunchControl.app`
- `~/Library/Logs/DiagnosticReports/LaunchControl-2026-12-15-033252.ips`
- `~/Library/Logs/DiagnosticReports/LaunchControl-2026-12-15-033245.ips`

_Importance: 3 · Confidence: 1_
