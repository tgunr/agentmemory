---
type: CommandRun
title: Inspect diagnostic reports and GitKraken directories
description: Reviewing system crashes and application support files
resource: agentmemory://observation/obs_mxoluuhr_b1f3cbfc7b93
tags: ["diagnostic reports", "system crashes", "ips files", "macOS diagnostics", "commandrun"]
timestamp: 2026-12-15T11:15:26.559960+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 3
confidence: 1
---
# Summary

The user ran a diagnostic command to list recent system crash reports and examine GitKraken configuration/support directories. This was likely done to troubleshoot system instability or application-specific issues.

## Facts
- Diagnostic reports show multiple recent crashes including hazelworker, Safari, LaunchControl, and nsattributedstringagent.
- Recent crash types include ExcUserFault and .ips files.
- The command inspected ~/Library/Logs/DiagnosticReports/, ~/Library/Application Support/GitKraken, and ~/.gitkraken.

## Concepts
- diagnostic reports
- system crashes
- ips files
- macOS diagnostics

## Files
- `~/Library/Logs/DiagnosticReports/`
- `~/Library/Application Support/GitKraken`
- `~/.gitkraken`

_Importance: 3 · Confidence: 1_
