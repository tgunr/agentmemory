---
type: CommandRun
title: List USAA finance files via SSH
description: Remote file system discovery on pro.local
resource: agentmemory://observation/obs_mtbgjbkk_d1d1ac76b762
tags: ["remote file discovery", "SSH", "data pipeline structure", "commandrun"]
timestamp: 2026-08-27T11:46:41.105063+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

The agent executed a remote find command via SSH to map the structure of the USAA finance directory. This identifies the location of raw CSV data and the subdirectories used for processing and analysis.

## Facts
- Target directory: ~/Documents/Finance/USAA
- Files found: bk_download_cc.csv, bk_download.csv
- Directory structure includes analysis, exports, processed, and raw folders

## Concepts
- remote file discovery
- SSH
- data pipeline structure

## Files
- `/Users/davec/Documents/Finance/USAA/raw/bk_download_cc.csv`
- `/Users/davec/Documents/Finance/USAA/raw/bk_download.csv`

_Importance: 3 · Confidence: 1_
