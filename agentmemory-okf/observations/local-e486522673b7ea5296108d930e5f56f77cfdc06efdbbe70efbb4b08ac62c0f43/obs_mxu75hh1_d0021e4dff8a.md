---
type: file_edit
title: Modified backup-check-monthly.py to conditionally use SSH
description: Ran terminal heredoc edit on ~/.hermes/profiles/systems/scripts/backup-check-monthly.py
resource: agentmemory://observation/obs_mxu75hh1_d0021e4dff8a
tags: ["conditional SSH execution", "Python script string replacement", "ZFS backup monitoring", "shell script hardening", "file_edit"]
timestamp: 2026-12-19T09:10:25.717170+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A Python heredoc edited the backup-check-monthly.py monitoring script to detect whether it runs on the PVE host itself and conditionally avoid SSH (SSH_PVE empty when on PVE, otherwise "ssh pve.root "). A backup was created first. The grep after editing revealed several hardcoded ssh pve.root references remain, so the conversion is incomplete.

## Facts
- Backed up script to backup-check-monthly.py.bak-mac with cp -p before editing
- Added HOST, ON_PVE, SSH_PVE, and OFFSITE_KEY variables so SSH is skipped when running natively on the PVE/ZFS host
- Replaced some hardcoded ssh pve.root calls with the SSH_PVE variable; grep showed remaining hardcoded occurrences on lines 12, 33, 36, 39, 41, 43, 48, 63, 67, 73
- Command completed successfully (exit_code 0, status ok, duration 1030 ms)
- Script path: /home/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py

## Concepts
- conditional SSH execution
- Python script string replacement
- ZFS backup monitoring
- shell script hardening

## Files
- `/home/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`
- `/home/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py.bak-mac`

_Importance: 5 · Confidence: 1_
