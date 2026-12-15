---
type: CommandRun
title: List email envelopes via Himalaya
description: Executing terminal command to fetch INBOX messages
resource: agentmemory://observation/obs_mxno4pss_5b9ee83a6153
tags: ["CLI email client", "himalaya", "IMAP envelopes", "security alert", "commandrun"]
timestamp: 2026-12-14T19:31:20.092850+00:00
source: agentmemory
session_id: local-9817207d7e45ebdf8881aa7074c6119aa3f98c96af887c506c3363798048a5aa
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command using the Himalaya CLI to list recent email envelopes in the INBOX. This provides a snapshot of recent communications, including a security alert from GitGuardian.

## Facts
- Command used: himalaya envelope list --account default --mailbox INBOX --json --page-size 100
- Retrieved multiple email envelopes including subjects from Work Sharp, ACME DOLL, KSGadgets, Robinhood, and GitGuardian.
- One critical email detected from GitGuardian regarding a "Secret detected in tgunr/hermes-agent".
- Mailbox target is the INBOX of the default account.

## Concepts
- CLI email client
- himalaya
- IMAP envelopes
- security alert

## Files
- `none`

_Importance: 3 · Confidence: 1_
