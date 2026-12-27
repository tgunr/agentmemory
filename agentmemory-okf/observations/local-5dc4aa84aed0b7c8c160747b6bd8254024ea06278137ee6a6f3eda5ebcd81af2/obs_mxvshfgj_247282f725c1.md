---
type: CommandRun
title: iCloud Drive directory listing and brctl diagnose on PDF
description: Terminal command listing iCloud Drive contents and collecting CloudDocs diagnostics for ARRL Handbook 2018.pdf
resource: agentmemory://observation/obs_mxvshfgj_247282f725c1
tags: ["iCloud Drive", "brctl diagnose", "CloudDocs diagnostics", "macOS file provider", "commandrun"]
timestamp: 2026-12-20T11:55:21.085161+00:00
source: agentmemory
session_id: local-5dc4aa84aed0b7c8c160747b6bd8254024ea06278137ee6a6f3eda5ebcd81af2
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect iCloud Drive contents and run brctl diagnose on a PDF file. The listing confirmed that iCloud Drive's Documents and Desktop folders are symlinks to the local ~/Documents and ~/Desktop. The brctl diagnose command gathered extensive CloudDocs/iCloud diagnostic logs and system state for troubleshooting iCloud Drive file provider issues related to ARRL Handbook 2018.pdf.

## Facts
- Command ran: ls -la on ~/Library/Mobile Documents/com~apple~CloudDocs/, Documents subdir, and brctl diagnose -d on /Users/davec/Documents/Books/ARRL Handbook 2018.pdf
- Exit code was 0 with no error
- Documents inside iCloud Drive is a symlink: Documents -> /Users/davec/Documents
- Desktop inside iCloud Drive is also a symlink: Desktop -> /Users/davec/Desktop
- brctl diagnose collected logs at /var/tmp/clouddocs-Mini-26.12.20-05.54.37
- Diagnostics sampled processes: bird[665], cloudd[653], ContainerMetadataExtractor[71717], fileproviderd[681], com.apple.CloudDocs.iCloudDriveFileProvider[1619], Finder[961]
- brctl diagnose output includes privacy warning about personal information (paths, iCloud username, computer name, IP addresses)
- Diagnostics collected: document-specific info, taskinfo, launchctl print, samples/vmmaps/heaps/malloc_history, filecoordination dump, system logarchive, daemon state, containers, clouddocs logs, cloudkit logs, syslog, crashes and spins, defaults for com.apple.bird and com.apple.iclouddrive.features, pcs status, Wallet diagnostics

## Concepts
- iCloud Drive
- brctl diagnose
- CloudDocs diagnostics
- macOS file provider

## Files
- `/Users/davec/Library/Mobile Documents/com~apple~CloudDocs/`
- `/Users/davec/Documents/Books/ARRL Handbook 2018.pdf`
- `/var/tmp/clouddocs-Mini-26.12.20-05.54.37`

_Importance: 4 · Confidence: 1_
