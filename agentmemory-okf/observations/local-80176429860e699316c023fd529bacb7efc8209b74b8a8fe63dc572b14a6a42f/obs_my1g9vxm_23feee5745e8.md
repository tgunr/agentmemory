---
type: CommandRun
title: Himalaya version and default mailbox envelope check
description: Terminal check of himalaya v2.1.0 and five cron emails in the default account
resource: agentmemory://observation/obs_my1g9vxm_23feee5745e8
tags: ["himalaya CLI", "mail envelope list", "cron notifications", "syncoid-runner", "ZFS datasets", "commandrun"]
timestamp: 2026-12-24T11:00:10.858053+00:00
source: agentmemory
session_id: local-80176429860e699316c023fd529bacb7efc8209b74b8a8fe63dc572b14a6a42f
importance: 2
confidence: 1
---
# Summary

The terminal confirmed a working himalaya CLI installation and successful listing of recent mail envelopes. The five messages are cron notifications about syncoid-runner cleanup jobs for several datasets, indicating routine scheduled mail activity. This is useful context for triaging mail or synchronization workflows.

## Facts
- The terminal command completed with exit code 0 in 2075 ms and no error.
- /opt/homebrew/bin/himalaya --version reported himalaya v2.1.0 with features +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir, built for macOS aarch64 with unknown git revision.
- The envelope list for account default with page-size 5 returned five messages from davec@carltontc.com dated 2026-12-24 04:00-06:00.
- Messages 370133, 370132, 370131, 370130, and 370129 all have subjects about Cron running /usr/local/bin/syncoid-runner --cleanup.
- Dataset mappings are 370133 alpha/sources (9.86 KiB), 370132 alpha/data (10.12 KiB), 370131 beta/ai (10.19 KiB), 370130 rpool/ROOT/pve-1 (9.90 KiB), and 370129 alpha/work (10.10 KiB).

## Concepts
- himalaya CLI
- mail envelope list
- cron notifications
- syncoid-runner
- ZFS datasets

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
