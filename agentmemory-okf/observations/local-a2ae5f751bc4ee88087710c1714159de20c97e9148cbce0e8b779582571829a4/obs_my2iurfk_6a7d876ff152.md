---
type: CommandRun
title: Himalaya email client lists 15 envelopes from default account
description: Terminal command executed himalaya v2.1.0 envelope list on macOS aarch64
resource: agentmemory://observation/obs_my2iurfk_6a7d876ff152
tags: ["himalaya email client", "IMAP/JMAP email protocol", "cron syncoid-runner", "envelope list", "commandrun"]
timestamp: 2026-12-25T05:00:10.208867+00:00
source: agentmemory
session_id: local-a2ae5f751bc4ee88087710c1714159de20c97e9148cbce0e8b779582571829a4
importance: 4
confidence: 1
---
# Summary

A terminal command ran himalaya v2.1.0 to list 15 email envelopes from the default account. The output included a mix of personal emails, notifications, and cron job reports from syncoid-runner. The command executed without errors, confirming the email client is functional with IMAP/JMAP support on macOS.

## Facts
- himalaya v2.1.0 built with smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir support
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 15
- Listed 15 email envelopes with IDs ranging from 370192 to 370206
- Multiple cron syncoid-runner emails from davec@carltondc.com for datasets dpool, rpool/ROOT/pve-1, alpha/documentation, beta/zips, alpha/www, beta/3cl
- Other senders include USAA, Instagram, ConservativeSense.com, The 713 Evening, ROCKLER, Northridge Recommendation Posts, Ruben, Etsy Sellers
- Task completed successfully (is_error: false, status: ok) in 2889ms

## Concepts
- himalaya email client
- IMAP/JMAP email protocol
- cron syncoid-runner
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
