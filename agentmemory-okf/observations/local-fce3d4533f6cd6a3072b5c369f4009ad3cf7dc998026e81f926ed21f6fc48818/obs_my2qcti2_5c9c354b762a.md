---
type: CommandRun
title: himalaya CLI version check and email envelope list
description: Terminal command ran himalaya --version and envelope list for default account
resource: agentmemory://observation/obs_my2qcti2_5c9c354b762a
tags: ["himalaya CLI", "email client", "IMAP/JMAP", "terminal command", "commandrun"]
timestamp: 2026-12-25T08:30:10.010735+00:00
source: agentmemory
session_id: local-fce3d4533f6cd6a3072b5c369f4009ad3cf7dc998026e81f926ed21f6fc48818
importance: 3
confidence: 1
---
# Summary

A terminal command executed himalaya --version followed by himalaya envelope list --account default --page-size 25. The CLI is version 2.1.0 on macOS aarch64 with support for SMTP, IMAP, JMAP, Gmail, and multiple mailbox backends. The envelope list returned 25 messages dated around December 24-25, 2026, from system cron alerts, financial services, social media, and newsletters.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, git unknown/rev unknown
- Compiled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Listed 25 email envelopes from default account with page-size 25
- Most recent email: Sanoid/Syncoid Monitoring: Critical Issues from root, 2026-12-25 00:00-06:00, 8.38 KiB
- Other senders include USAA, Instagram, ConservativeSense.com, davec@carltontc.com, The 713 Evening, ROCKLER, Etsy Sellers, Ruben, Northridge Recommendation Posts
- Command duration 1709ms, status ok, no error

## Concepts
- himalaya CLI
- email client
- IMAP/JMAP
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
