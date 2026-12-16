---
type: discovery
title: End-to-end mail delivery verification
description: Validation of mail sending across PVE, Mini, Pro, and iCloud/Gmail
resource: agentmemory://observation/obs_mxoy9tpv_ea8e8dfac3a3
tags: ["Postfix relayhost", "msmtp", "IMAP SEARCH HEADER", "end-to-end mail verification", "Debian Trixie", "discovery"]
timestamp: 2026-12-15T17:03:00.787378+00:00
source: agentmemory
session_id: local-74a7dae11ccc5ee68264003ba16da7e4f3501f489c46c6c8514d79f6d8d5f1f1
importance: 6
confidence: 1
---
# Summary

The agent verified the entire mail delivery chain by performing live tests across multiple hosts and checking receipts via IMAP. This confirmed that Postfix and msmtp configurations are working correctly and identified a documentation discrepancy regarding the PVE version.

## Facts
- PVE.local uses Postfix relayhost via smtp.gmail.com:587 with SASL and sender canonicalization to davec@carltontc.com.
- Mini.local and pro.local use Homebrew msmtp 1.8.34 with a sendmail shim.
- admin@carltontc.com is a valid recipient; external iCloud probes successfully land in the Gmail INBOX.
- Gmail internal self-sends to admin@carltontc.com are filtered to \Sent rather than \INBOX.
- PVE.local is running Debian Trixie / PVE 9.2.24, contradicting documentation in pveroot/AGENTS.md which claims Debian 12 / PVE 8.2.7.

## Concepts
- Postfix relayhost
- msmtp
- IMAP SEARCH HEADER
- end-to-end mail verification
- Debian Trixie

## Files
- `pveroot/AGENTS.md`

_Importance: 6 · Confidence: 1_
