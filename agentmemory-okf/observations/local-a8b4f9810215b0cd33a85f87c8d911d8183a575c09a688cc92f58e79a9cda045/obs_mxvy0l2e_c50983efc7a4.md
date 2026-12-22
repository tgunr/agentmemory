---
type: CommandRun
title: Checked himalaya version and listed recent default-account mail
description: Ran himalaya v2.1.0 envelope list with page size 25 for the default account
resource: agentmemory://observation/obs_mxvy0l2e_c50983efc7a4
tags: ["himalaya CLI", "mail envelope listing", "IMAP", "maildir", "syncoid-runner", "cron cleanup", "commandrun"]
timestamp: 2026-12-20T14:30:12.901394+00:00
source: agentmemory
session_id: local-a8b4f9810215b0cd33a85f87c8d911d8183a575c09a688cc92f58e79a9cda045
importance: 3
confidence: 1
---
# Summary

The agent verified the installed himalaya mail client and inspected the latest mail envelopes for the default account. The output was mostly newsletter/spam-like items plus scheduled syncoid cleanup notifications, and it was truncated after message ID 369774.

## Facts
- himalaya version is v2.1.0 with features +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Build is macos aarch64 with git revision unknown
- Envelope list for account default returned message IDs from 369791 down to 369774 before output truncation
- Recent messages include newsletters and marketing from Perplexity, Harbor Freight, KSGadgets, ReciMe, BackerHome, Kickstarter, Tangle, Medium Daily Digest, and Houston Chronicle
- Cron messages from davec@carltontc.com reference /usr/local/bin/syncoid-runner --cleanup for datasets rpool/ROOT/pve-1, beta/design, beta/ai, and alpha/sources

## Concepts
- himalaya CLI
- mail envelope listing
- IMAP
- maildir
- syncoid-runner
- cron cleanup

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
