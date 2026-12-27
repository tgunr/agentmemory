---
type: CommandRun
title: himalaya read email revealing Sanoid/Syncoid critical issues on pve
description: Cron task read message 370020 via himalaya CLI
resource: agentmemory://observation/obs_mxzvhrur_bd54a2daa616
tags: ["email monitoring", "Sanoid/Syncoid", "Proxmox VE (pve)", "cron", "himalaya CLI", "syncoid logs", "commandrun"]
timestamp: 2026-12-23T08:30:40.707571+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 6
confidence: 1
---
# Summary

A scheduled cron task used the himalaya CLI to read email message 370020 from the default account. The message is a Sanoid/Syncoid monitoring alert reporting critical issues on host pve, specifically errors found in recent syncoid logs. The command completed successfully in 1947 ms with exit code 0.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 370020 2>&1 | head -60
- Message ID: 370020, account: default
- From: root <davec@carltontc.com>, Subject: Sanoid/Syncoid Monitoring: Critical Issues
- Body: Critical Issues Found on pve; Errors found in recent syncoid logs
- Exit code: 0, duration: 1947 ms, status: ok
- Task ID: cron:4146a8cc1cca:6f68a8f2bc234c149e0a4f5e5853cdd6

## Concepts
- email monitoring
- Sanoid/Syncoid
- Proxmox VE (pve)
- cron
- himalaya CLI
- syncoid logs

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 6 · Confidence: 1_
