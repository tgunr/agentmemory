---
type: CommandRun
title: Himalaya email CLI version check and envelope list
description: Terminal command ran himalaya --version and envelope list for default account
resource: agentmemory://observation/obs_mxwnqgny_e6a6db4f95f2
tags: ["himalaya", "email client CLI", "envelope listing", "commandrun"]
timestamp: 2026-12-21T02:30:10.654845+00:00
source: agentmemory
session_id: local-dabedc37cce08508f79ee2ed8e2ba71d482ca3d3df6d294e0e9c10b807aab370
importance: 3
confidence: 1
---
# Summary

A terminal command verified himalaya email client version v2.1.0 and listed the 15 most recent email envelopes from the default account. The output shows a mix of personal correspondence, automated cron job notifications, and commercial emails, confirming the CLI is functional and configured with multiple backend support.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Build: macos aarch64, git revision unknown
- Listed 15 most recent envelopes from default account sorted by date
- Most recent email ID 369823 from Green Tractor Talk dated 2026-12-21 02:02+00:00
- Multiple cron syncoid-runner emails from davec@carltontc.com for datasets pve-1, dpool, alpha/documentation, beta/zips, beta/3cl, alpha/www
- Other senders include FedEx Delivery Manager, PwnCNC, IMDb, ROCKLER, USAA, Kickstarter Pledges, Houston Chronicle, MoreBeer!

## Concepts
- himalaya
- email client CLI
- envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
