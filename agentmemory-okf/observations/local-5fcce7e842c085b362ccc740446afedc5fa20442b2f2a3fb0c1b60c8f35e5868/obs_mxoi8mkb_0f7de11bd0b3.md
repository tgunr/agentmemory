---
type: CommandRun
title: Analyze LaunchControl crash logs and preferences
description: Diagnostic investigation of EXC_BAD_ACCESS in LaunchControl
resource: agentmemory://observation/obs_mxoi8mkb_0f7de11bd0b3
tags: ["EXC_BAD_ACCESS", "SIGSEGV", "KERN_INVALID_ADDRESS", "null pointer dereference", "dispatch_once", "macOS DiagnosticReports", "commandrun"]
timestamp: 2026-12-15T09:34:11.003378+00:00
source: agentmemory
session_id: local-5fcce7e842c085b362ccc740446afedc5fa20442b2f2a3fb0c1b60c8f35e5868
importance: 7
confidence: 1
---
# Summary

The user ran a script to parse macOS .ips diagnostic reports and inspect LaunchControl application properties. The analysis revealed repeated segmentation faults (SIGSEGV) at a near-null address, suggesting a null pointer dereference during dispatching in a detached initialization thread.

## Facts
- Two crash reports found in /Users/davec/Library/Logs/DiagnosticReports/LaunchControl-*.ips
- Exception type: EXC_BAD_ACCESS (SIGSEGV) with KERN_INVALID_ADDRESS at 0x0000000000000010
- Faulting thread is 'LaunchControl detached init' (thread 12)
- Crash occurs in frames involving _dispatch_client_callout and _dispatch_once_callout
- Sparkle preference 'SULastCheckTime' is recorded as 2026-07-06

## Concepts
- EXC_BAD_ACCESS
- SIGSEGV
- KERN_INVALID_ADDRESS
- null pointer dereference
- dispatch_once
- macOS DiagnosticReports

## Files
- `/Users/davec/Library/Logs/DiagnosticReports/LaunchControl-2026-12-15-033245.ips`
- `/Users/davec/Library/Logs/DiagnosticReports/LaunchControl-2026-12-15-033252.ips`
- `/Applications/LaunchControl.app`

_Importance: 7 · Confidence: 1_
