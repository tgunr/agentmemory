---
type: CommandRun
title: List Himalaya email accounts
description: Verified configured mail accounts via Himalaya CLI
resource: agentmemory://observation/obs_mtrxo95a_039b528de715
tags: ["Himalaya CLI", "email account configuration", "IMAP", "SMTP", "commandrun"]
timestamp: 2026-09-08T00:30:43.531649+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_193018
importance: 2
confidence: 1
---
# Summary

The agent ran himalaya account list to inspect configured email accounts. It confirmed one default account using IMAP and SMTP backends, indicating the CLI mail setup is available for reading and sending mail.

## Facts
- Command: himalaya account list
- Exit code 0 with no errors
- Single account named "default" with IMAP and SMTP backends
- "default" is marked as the DEFAULT account

## Concepts
- Himalaya CLI
- email account configuration
- IMAP
- SMTP

_Importance: 2 · Confidence: 1_
