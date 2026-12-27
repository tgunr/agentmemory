---
type: CommandRun
title: Cron email check: Sanoid/Syncoid critical alert found; himalaya search syntax error
description: Cron task 4146a8cc checked Gmail for emails after 2026-12-21 and read message 369927
resource: agentmemory://observation/obs_my054sp6_de4ac0db6e68
tags: ["Sanoid/Syncoid monitoring", "Proxmox VE (pve)", "himalaya CLI", "email alert", "commandrun"]
timestamp: 2026-12-23T13:00:31.434948+00:00
source: agentmemory
session_id: local-6a9a314bdcbe560189985724c4a06ec08b889de18e15428f383c3f8d86cd583d
importance: 6
confidence: 1
---
# Summary

A cron job checked for recent emails and found a Sanoid/Syncoid monitoring alert reporting critical issues on pve (Proxmox VE) with errors in recent syncoid logs. The Gmail envelope search command failed due to a CLI syntax error (flag placed inside quoted query), but the subsequent message read succeeded, revealing the critical alert.

## Facts
- himalaya envelope search failed: `--page-size 100` was incorrectly placed inside the quoted query string instead of as a separate CLI flag
- himalaya message read 369927 succeeded: email from root (davec@carltontc.com) to root@localhost dated Tue 22 Dec 2026 00:00:30 -0600
- Email subject: "Sanoid/Syncoid Monitoring: Critical Issues"
- Email body: "Critical Issues Found on pve: - Errors found in recent syncoid logs"
- Account used for search was gmail; account used for read was default

## Concepts
- Sanoid/Syncoid monitoring
- Proxmox VE (pve)
- himalaya CLI
- email alert

_Importance: 6 · Confidence: 1_
