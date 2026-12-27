---
type: CommandRun
title: himalaya CLI version check and envelope list
description: Ran /opt/homebrew/bin/himalaya --version and envelope list for default account
resource: agentmemory://observation/obs_mxzebvqo_40c1c7dbefc5
tags: ["himalaya email client", "terminal command execution", "email envelope listing", "JMAP/IMAP/SMTP", "commandrun"]
timestamp: 2026-12-23T00:30:12.336302+00:00
source: agentmemory
session_id: local-22dc93bb94ff175e7d49403539301a37398cdd858beb856ae5b127662cc44316
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to verify the himalaya email CLI version and list recent envelopes from the default account. The command succeeded, confirming himalaya v2.1.0 is installed with IMAP, JMAP, SMTP, and other features enabled on macOS aarch64. The envelope list retrieved 15 emails dated December 22, 2026, including system cron notifications and commercial messages.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, git revision unknown
- Enabled features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Command completed successfully (status: ok) in 1379ms with no error
- Envelope list shows 15 most recent emails from default account including cron syncoid-runner jobs, Amazon orders, and newsletters
- Emails dated 2026-12-22 with IDs ranging from 369997 to 370011

## Concepts
- himalaya email client
- terminal command execution
- email envelope listing
- JMAP/IMAP/SMTP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
