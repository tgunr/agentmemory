---
type: CommandRun
title: iCloud sync status scan of Documents folder failed entirely
description: Python script walked /Users/davec/Documents and ran mdls on 65,572 files; all errored
resource: agentmemory://observation/obs_mxvsg20d_0a0dd672a725
tags: ["mdls macOS metadata", "iCloud ubiquitous status", "os.walk directory traversal", "commandrun"]
timestamp: 2026-12-20T11:54:17.004038+00:00
source: agentmemory
session_id: local-5dc4aa84aed0b7c8c160747b6bd8254024ea06278137ee6a6f3eda5ebcd81af2
importance: 5
confidence: 1
---
# Summary

A Python script traversed all 65,572 files in /Users/davec/Documents, invoking mdls -raw on each to read iCloud/ubiquitous sync metadata. Every file returned a non-zero exit code from mdls, so no sync status was successfully read—every file landed in the error list. This suggests mdls may not be available, not permitted, or the files don't have Spotlight metadata in this environment.

## Facts
- Command: python3 heredoc script scanning /Users/davec/Documents
- Total files walked: 65,572
- mdls keys queried: kMDItemIsUbiquitous, kMDItemIsDownloaded, kMDItemDownloadingStatus, kMDItemSize, kMDItemFSName
- ubiquitous_count: 0
- not_downloaded_count: 0
- downloading_count: 0
- error_count: 65,572 (all files errored)
- Sample errored files: AutoSave_14454.lbrn2, RhinoDebugMessages.txt, .DS_Store, .localized, various .pdf and .3dc files
- Exit code: 0; auto-approved via saved 'always' approval for heredoc script execution

## Concepts
- mdls macOS metadata
- iCloud ubiquitous status
- os.walk directory traversal

## Files
- `/Users/davec/Documents`

_Importance: 5 · Confidence: 1_
