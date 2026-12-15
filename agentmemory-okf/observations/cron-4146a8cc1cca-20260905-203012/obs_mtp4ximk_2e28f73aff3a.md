---
type: CommandRun
title: List Himalaya accounts and envelopes
description: Checking email account configuration and recent messages
resource: agentmemory://observation/obs_mtp4ximk_2e28f73aff3a
tags: ["IMAP", "SMTP", "CLI email client", "himalaya", "commandrun"]
timestamp: 2026-09-06T01:30:34.502171+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_203012
importance: 3
confidence: 1
---
# Summary

Executed himalaya CLI commands to verify account status and list email envelopes. Confirmed the existence of a default IMAP/SMTP account, though no specific messages were returned in the initial head output.

## Facts
- The 'default' account is configured with IMAP and SMTP backends.
- The 'default' account is marked as the default account.
- The envelope list command returned headers but no message rows for the date 2026-09-06.

## Concepts
- IMAP
- SMTP
- CLI email client
- himalaya

_Importance: 3 · Confidence: 1_
