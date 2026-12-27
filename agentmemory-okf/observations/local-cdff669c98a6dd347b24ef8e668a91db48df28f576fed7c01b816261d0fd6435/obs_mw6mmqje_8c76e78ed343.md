---
type: CommandRun
title: macOS QuickLook process and diagnostic log inspection
description: User ran ps/grep and ls to inspect QuickLook-related processes, crash logs, and caches
resource: agentmemory://observation/obs_mw6mmqje_8c76e78ed343
tags: ["macOS QuickLook", "QuickLookThumbnailing framework", "DiagnosticReports crash logs", "process inspection", "commandrun"]
timestamp: 2026-11-07T16:37:34.295543+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 3
confidence: 1
---
# Summary

A terminal command inspected macOS QuickLook system state by listing matching processes, recent diagnostic reports, and QuickLook cache directories. Several QuickLook system services and the QLVideo thumbnailer extension are actively running. Diagnostic reports in ~/Library/Logs/DiagnosticReports/ are present but appear to be SFA/Trial-related rather than QuickLook-specific crashes, and no QuickLook cache directories were found.

## Facts
- Command: ps aux | grep -iE 'quicklook|qlmanage' | grep -v grep; echo "=== recent QL-related crash logs ==="; ls -lat ~/Library/Logs/DiagnosticReports/ 2>/dev/null | head -15; echo "=== quicklook dirs ==="; ls -la ~/Library/Caches/com.apple.QuickLook* 2>/dev/null | head
- Exit code: 0, no error
- Running QL processes: QLVideo Thumbnailer.appex (PID 86303), com.apple.quicklook.ThumbnailsAgent (PID 631), QuickLookUIService.xpc (PIDs 630, 28702), quicklookd (PID 49205)
- DiagnosticReports directory listing shows SFA-*.json and proactive_event_tracker mini diag files dated Nov 5-6 2026, no explicit QuickLook crash reports visible
- ~/Library/Caches/com.apple.QuickLook* directory listing produced no output
- User account: davec

## Concepts
- macOS QuickLook
- QuickLookThumbnailing framework
- DiagnosticReports crash logs
- process inspection

## Files
- `~/Library/Logs/DiagnosticReports/`
- `~/Library/Caches/com.apple.QuickLook*`

_Importance: 3 · Confidence: 1_
