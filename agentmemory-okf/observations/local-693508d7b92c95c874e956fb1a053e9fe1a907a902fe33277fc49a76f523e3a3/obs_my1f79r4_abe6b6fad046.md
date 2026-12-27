---
type: CommandRun
title: Listed default mailbox envelopes with himalaya CLI
description: Terminal command succeeded in 2038 ms
resource: agentmemory://observation/obs_my1f79r4_abe6b6fad046
tags: ["himalaya CLI", "mail envelope listing", "IMAP email client", "commandrun"]
timestamp: 2026-12-24T10:30:09.184990+00:00
source: agentmemory
session_id: local-693508d7b92c95c874e956fb1a053e9fe1a907a902fe33277fc49a76f523e3a3
importance: 2
confidence: 1
---
# Summary

The terminal check confirmed the himalaya mail CLI is available and functional for listing the default mailbox. The command completed successfully and exposed the ten most recent messages, mostly operational and monitoring mail plus a few news and finance alerts.

## Facts
- himalaya v2.1.0 is installed with features smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, and pimdir, built for macOS aarch64.
- Ran himalaya --version and envelope list for account default with page-size 10, piped to head -40; exit code 0 and duration 2038 ms.
- The listing returned 10 envelopes with IDs 370124 through 370133, including cron syncoid-runner cleanup jobs for datasets alpha/sources, alpha/data, beta/ai, rpool/ROOT/pve-1, and alpha/work; Navigraph AIRAC Cycle 2613; a USAA debit alert; Sanoid/Syncoid monitoring warnings and critical issues; and an Affinity article.

## Concepts
- himalaya CLI
- mail envelope listing
- IMAP email client

_Importance: 2 · Confidence: 1_
