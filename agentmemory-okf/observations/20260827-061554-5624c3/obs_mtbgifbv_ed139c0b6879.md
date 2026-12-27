---
type: CommandRun
title: List backup download CSVs on pro.local via SSH
description: Ran ls -la on remote host to inspect downloaded files
resource: agentmemory://observation/obs_mtbgifbv_ed139c0b6879
tags: ["SSH remote command execution", "ファイル一覧確認 / remote file listing", "CSV backup files", "commandrun"]
timestamp: 2026-08-27T11:45:59.316252+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 2
confidence: 1
---
# Summary

Executed an SSH command on pro.local to list files matching ~/Downloads/bk_download*. Two CSV files were found with recent timestamps from August 27, indicating recent backup downloads. The command succeeded with no errors.

## Facts
- Host: pro.local
- Command: ssh pro.local 'ls -la ~/Downloads/bk_download*'
- Found /Users/davec/Downloads/bk_download_cc.csv: 3860 bytes, Aug 27 06:30
- Found /Users/davec/Downloads/bk_download.csv: 54382 bytes, Aug 27 06:22
- Owner: davec, group: staff
- Exit code: 0, no errors

## Concepts
- SSH remote command execution
- ファイル一覧確認 / remote file listing
- CSV backup files

## Files
- `/Users/davec/Downloads/bk_download_cc.csv`
- `/Users/davec/Downloads/bk_download.csv`

_Importance: 2 · Confidence: 1_
