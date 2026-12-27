---
type: CommandRun
title: Himalaya CLI version and account list retrieved
description: Terminal command executed to check himalaya version and configured accounts
resource: agentmemory://observation/obs_my2gpkcd_3e0c24090363
tags: ["himalaya", "email client CLI", "IMAP SMTP", "commandrun"]
timestamp: 2026-12-25T04:00:08.509497+00:00
source: agentmemory
session_id: local-48d83b19bef60c38062dec5fcdf651d38a1f53965ef12a46fc39f4b24b5090f7
importance: 3
confidence: 1
---
# Summary

A terminal command was run to check the version and account configuration of the himalaya email CLI. The tool returned version 2.1.0 with multiple backend features enabled and listed two accounts, default and gmail, both using imap and smtp backends. The command completed successfully with exit code 0 in 965 ms.

## Facts
- Command: /opt/homebrew/bin/himalaya --version; /opt/homebrew/bin/himalaya account list 2&>1 | head -20
- himalaya v2.1.0 built for macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Two accounts configured: default (imap, smtp, default=yes) and gmail (imap, smtp)
- Exit code 0, duration 965 ms, no errors

## Concepts
- himalaya
- email client CLI
- IMAP SMTP

_Importance: 3 · Confidence: 1_
