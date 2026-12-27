---
type: CommandRun
title: Himalaya email CLI version check and envelope list
description: Terminal command listing envelopes from default mail account
resource: agentmemory://observation/obs_my3256yk_7fba3b5920a2
tags: ["email CLI client", "himalaya", "IMAP JMAP envelope listing", "commandrun"]
timestamp: 2026-12-25T14:00:09.596252+00:00
source: agentmemory
session_id: local-9ac07652da10c3ac2e428c7d6a8dd011892e5f5ba86408c28845cd6de3453f42
importance: 3
confidence: 1
---
# Summary

The terminal executed a himalaya CLI command to verify the version and list email envelopes from the default account. Himalaya v2.1.0 is installed on macOS aarch64 with support for multiple mail protocols including SMTP, IMAP, JMAP, and Gmail. The command successfully retrieved 15 recent emails from various senders such as Fidelity, USAA, Chase, and Medium, confirming the email client is operational.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64 with features smtp imap jmap gmail m2dir rustls-ring msgraph maildir pimdir
- Listed 15 envelopes from account default with subjects, senders, dates, and sizes
- Most recent email ID 370225 from Fidelity Investments dated 2026-12-25 08:39-05:00
- Command completed successfully in 2080ms with no errors

## Concepts
- email CLI client
- himalaya
- IMAP JMAP envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
