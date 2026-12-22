---
type: CommandRun
title: List mail envelopes with himalaya (default account, page size 60)
description: Terminal command to enumerate email messages via himalaya CLI
resource: agentmemory://observation/obs_mxvsnyym_e2aadfc039c4
tags: ["himalaya CLI email client", "envelope list command", "mailbox account enumeration", "syncoid/sanoid backup monitoring", "commandrun"]
timestamp: 2026-12-20T12:00:26.299912+00:00
source: agentmemory
session_id: local-ff6f5732b2087811565b6601539732c6265b75a2c9e1a3d2148a00c2344b57cc
importance: 2
confidence: 1
---
# Summary

The agent ran himalaya to enumerate the default mail account's envelopes, revealing a mix of marketing spam, shipping notifications, and infrastructure cron/monitoring reports. The listing is useful for locating specific emails by ID or subject, though output was truncated beyond ID 369761.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60, piped through sed to show first 80 lines, stderr redirected to stdout, timeout 120s.
- Output is a formatted table with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE.
- Most recent messages IDs 369778-369762 include marketing emails from Kickstargogo (portable electric cooking, titanium air sunglasses), Internxt 87% off, Harvey Tools holiday deals, Amazon shipping notification for Arts & Crafts, Wikiloc gift of a walk, Harbor Freight 12 Days of Deals (Day 9), Quora updates from Eric Lowe.
- Infrastructure/cron emails: multiple Cron messages from davec@carltontc.com for /usr/local/bin/syncoid-runner --cleanup on datasets beta/ai, alpha/sources, rpool/ROOT/pve-1, alpha/work, alpha/data, and Sanoid/Syncoid Monitoring alerts (Warnings, Critical Issues) from root.
- Output was truncated after message 369761.

## Concepts
- himalaya CLI email client
- envelope list command
- mailbox account enumeration
- syncoid/sanoid backup monitoring

_Importance: 2 · Confidence: 1_
