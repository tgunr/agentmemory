---
type: CommandRun
title: Listed INBOX emails via himalaya CLI
description: Ran himalaya envelope list to inspect recent INBOX messages
resource: agentmemory://observation/obs_mxwt3x40_2700198fdafd
tags: ["himalaya email CLI", "cron syncoid-runner ZFS datasets", "INBOX email listing", "commandrun"]
timestamp: 2026-12-21T05:00:36.576212+00:00
source: agentmemory
session_id: local-715e281d1d1f07d6f2fee558a2067f39086af1f7eb0539d706a42a7a01b68041
importance: 3
confidence: 1
---
# Summary

A terminal command used himalaya to list the default account's INBOX, returning a formatted table of recent emails. The inbox contains a mix of personal/newsletter emails and automated cron job notifications from syncoid-runner reporting ZFS dataset replication status. This reveals the system's backup/cron activity and recent email traffic without modifying any files.

## Facts
- Command: cd ~ && /opt/homebrew/bin/himalaya envelope list --account default -m INBOX -s 30 -w 200 >&1
- Tool: terminal, status: ok, duration: 1516ms, no error
- Task ID: cron:4146a8cc1cca:6ed585e85cde42cca6e8393e5f9f86f6
- Output is a table of email IDs, subjects, senders, dates, and sizes from INBOX
- Multiple cron syncoid-runner emails from davec@carltontc.com for ZFS datasets (pve-1, dpool, alpha/documentation, beta/zips, beta/3cl, alpha/www)
- Other emails include FOR RENT, Green Tractor Talk, FedEx Delivery Manager, IMDb, USAA, PwnCNC, ROCKLER, Kickstarter, Houston Chronicle

## Concepts
- himalaya email CLI
- cron syncoid-runner ZFS datasets
- INBOX email listing

_Importance: 3 · Confidence: 1_
