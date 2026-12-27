---
type: CommandRun
title: SSH move command failed: destination is not a directory
description: Remote file operation on pro.local
resource: agentmemory://observation/obs_mtbgiqoh_4d6e7c427bac
tags: ["SSH remote file operations", "mv command", "commandrun"]
timestamp: 2026-08-27T11:46:14.025799+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 3
confidence: 1
---
# Summary

An SSH command attempted to move two CSV files from ~/Downloads to ~/Documents/Finance/USAA/raw/ on remote host pro.local, but the destination path exists as a non-directory file, causing mv to fail. The command exited with code 0 despite the mv error, so the files were not moved.

## Facts
- Command: ssh pro.local 'mv ~/Downloads/bk_download.csv ~/Downloads/bk_download_cc.csv ~/Documents/Finance/USAA/raw/'
- Error: mv: /Users/davec/Documents/Finance/USAA/raw/ is not a directory
- Exit code: 0
- Source files: bk_download.csv and bk_download_cc.csv in ~/Downloads/
- Destination resolved to /Users/davec/Documents/Finance/USAA/raw/ on pro.local

## Concepts
- SSH remote file operations
- mv command

## Files
- `/Users/davec/Documents/Finance/USAA/raw/`

_Importance: 3 · Confidence: 1_
