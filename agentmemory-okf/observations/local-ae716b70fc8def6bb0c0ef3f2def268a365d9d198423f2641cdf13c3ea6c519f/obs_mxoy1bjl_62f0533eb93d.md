---
type: discovery
title: End-to-end mail delivery verification results
description: Validation of mail routing from PVE and macOS hosts to Gmail
resource: agentmemory://observation/obs_mxoy1bjl_62f0533eb93d
tags: ["SMTP relay", "IMAP verification", "Postfix", "msmtp", "himalaya email client", "end-to-end testing", "discovery"]
timestamp: 2026-12-15T16:56:23.985501+00:00
source: agentmemory
session_id: local-ae716b70fc8def6bb0c0ef3f2def268a365d9d198423f2641cdf13c3ea6c519f
importance: 5
confidence: 1
---
# Summary

The user performed an end-to-end test of the mail delivery pipeline across multiple hosts (PVE and macOS). All hosts successfully relayed mail to Gmail using TLS 1.3, and receipt was confirmed by inspecting the mailbox via IMAP.

## Facts
- PVE.local (Postfix 3.10.13) successfully sent mail via smtp.gmail.com:587.
- Mini.local and pro.local (msmtp 1.8.34) successfully sent mail via smtp.gmail.com:587.
- Verification used 'himalaya' v2.1.0 to fetch mail via IMAP from davec@carltontc.com.
- All test messages were verified via Message-ID in Gmail's [Gmail]/All Mail.
- No configuration changes were required as all hosts passed on the first attempt.

## Concepts
- SMTP relay
- IMAP verification
- Postfix
- msmtp
- himalaya email client
- end-to-end testing

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/.env`
- `~/.msmtp.log`

_Importance: 5 · Confidence: 1_
