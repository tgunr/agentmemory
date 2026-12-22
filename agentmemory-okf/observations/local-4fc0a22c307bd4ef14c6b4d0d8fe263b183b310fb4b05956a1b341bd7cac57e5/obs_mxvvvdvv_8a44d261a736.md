---
type: CommandRun
title: Himalaya CLI version and default mailbox listing check
description: Terminal check of Himalaya v2.1.0 and recent envelopes for account default
resource: agentmemory://observation/obs_mxvvvdvv_8a44d261a736
tags: ["Himalaya CLI", "mail envelope listing", "terminal command", "IMAP account", "commandrun"]
timestamp: 2026-12-20T13:30:11.081198+00:00
source: agentmemory
session_id: local-4fc0a22c307bd4ef14c6b4d0d8fe263b183b310fb4b05956a1b341bd7cac57e5
importance: 2
confidence: 1
---
# Summary

The agent ran a Himalaya CLI diagnostic to verify the installed mail client and inspect the default account's recent inbox. The command succeeded and exposed a populated mailbox with marketing, cron, and shipping messages, indicating functional mail client features and a usable default account.

## Facts
- Command `/opt/homebrew/bin/himalaya --version; echo "---"; /opt/homebrew/bin/himalaya envelope list --account default --page-size 15 2>&1 | tail -40` completed with exit code 0.
- Himalaya reports v2.1.0 built for macOS aarch64 with features +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir.
- Envelope listing for account `default` returned the 15 most recent messages, IDs 369769 through 369783.
- Newest message ID 369783 has subject "Don't Miss NYCTO M6: First-Ever Dual-Lens Night Vision at 2,000m", from Kickstarter Pledges, dated 2026-12-20 12:57+00:00, size 63.53 KiB.
- The listing includes cron notifications from davec@carltontc.com, including syncoid-runner cleanup jobs for datasets alpha/sources, alpha/work, alpha/data, and rpool/ROOT/pve-1, plus an anacron daily cron message.
- Other recent senders include Tangle, Medium Daily Digest, Houston Chronicle, Internxt, Harvey Tools, and Amazon.com.

## Concepts
- Himalaya CLI
- mail envelope listing
- terminal command
- IMAP account

_Importance: 2 · Confidence: 1_
