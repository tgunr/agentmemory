---
type: CommandRun
title: Himalaya CLI lists 15 envelopes from default mail account
description: Terminal command executed himalaya envelope list on macOS
resource: agentmemory://observation/obs_my02z7su_4b1cb2abac46
tags: ["Himalaya CLI", "email envelope listing", "IMAP/JMAP mail client", "command-line email", "commandrun"]
timestamp: 2026-12-23T12:00:11.838037+00:00
source: agentmemory
session_id: local-65308a3f59e2713b85dff8ada54a5da5f4dd9eb51df5c999ef45786cdd6107f6
importance: 3
confidence: 1
---
# Summary

A terminal command checked the Himalaya CLI version and listed 15 recent email envelopes from the default account. The output confirms v2.1.0 is built for macOS aarch64 with SMTP, IMAP, JMAP, and other backend support enabled. The inbox contains repair notifications, security alerts from X, cron job reports, and newsletters dated 2026-12-23.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya, build: macos aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command executed: himalaya --version; himalaya envelope list --account default --page-size 15 2>&1 | head -40
- Retrieved 15 email envelopes with IDs ranging from 370021 to 370037
- Most recent email: "We've received your repair request" from TECHY CONROE at 2026-12-23 11:48+00:00 (16.53 KiB)
- Multiple cron syncoid-runner notifications from davec@carltontc.com dated 2026-12-23 04:00-06:00
- Command completed successfully in 1752 ms with no errors

## Concepts
- Himalaya CLI
- email envelope listing
- IMAP/JMAP mail client
- command-line email

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
