---
type: CommandRun
title: himalaya email client lists envelopes
description: Ran himalaya v2.1.0 envelope list on macOS aarch64
resource: agentmemory://observation/obs_mxxtj7pc_45aaf287c73f
tags: ["email client CLI", "himalaya", "envelope list", "commandrun"]
timestamp: 2026-12-21T22:00:16.320511+00:00
source: agentmemory
session_id: local-01301d93046827f533dce01341e48255ff6a19804a32579fdc1b80fe9855f62c
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya v2.1.0 to list email envelopes for the default account, returning version details and a table of recent emails. The output includes senders such as Amazon and FedEx, along with cron job notifications from davec@carltontc.com, all dated December 21, 2026.

## Facts
- Command: /opt/homebrew/bin/himalaya --version; /opt/homebrew/bin/himalaya envelope list --account default --page-size 40 2&>1 | head -60
- himalaya version: v2.1.0 with features +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Build: macos aarch64
- Listed emails from senders including Amazon.com, FedEx Delivery Manager, davec@carltontc.com, and others
- Subjects include Amazon orders, syncoid-runner cron job notifications, and holiday giveaways
- Task ID: cron:4146a8cc1cca:09298e1336374ae0a727161f6e7eb6a9
- Tool call ID: call_ee215e943687d26896400d0b
- Duration: 2792 ms, status ok, no error

## Concepts
- email client CLI
- himalaya
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
