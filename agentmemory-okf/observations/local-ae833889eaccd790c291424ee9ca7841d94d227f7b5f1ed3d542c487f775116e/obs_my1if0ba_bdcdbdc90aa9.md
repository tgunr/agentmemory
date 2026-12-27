---
type: discovery
title: Verified Himalaya CLI v2.1.0 and mail accounts
description: Cron task checked installed mail client and configured accounts via terminal
resource: agentmemory://observation/obs_my1if0ba_bdcdbdc90aa9
tags: ["Himalaya CLI", "terminal command execution", "IMAP/SMTP mail configuration", "discovery"]
timestamp: 2026-12-24T12:00:09.046872+00:00
source: agentmemory
session_id: local-ae833889eaccd790c291424ee9ca7841d94d227f7b5f1ed3d542c487f775116e
importance: 2
confidence: 1
---
# Summary

The terminal command confirmed the installed Himalaya mail CLI version and its available backends, then listed configured email accounts. This establishes that both IMAP/SMTP account configurations are present for use by later mail operations.

## Facts
- Himalaya v2.1.0 is installed at /opt/homebrew/bin/himalaya and was invoked successfully with exit code 0.
- Build is macos aarch64 with features including smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, and pimdir.
- Account list shows two accounts: default (backends imap, smtp; default yes) and gmail (backends imap, smtp).

## Concepts
- Himalaya CLI
- terminal command execution
- IMAP/SMTP mail configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
