---
type: CommandRun
title: Himalaya email CLI version and envelope list queried
description: Terminal command ran himalaya --version and envelope list for default account
resource: agentmemory://observation/obs_mxzwjrep_2b285e76432e
tags: ["himalaya email client", "IMAP/JMAP email access", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T09:00:13.057918+00:00
source: agentmemory
session_id: local-0b2ffe407970f988a52e0cd253944826424c560bcec9a73649d1e4722c281845
importance: 3
confidence: 1
---
# Summary

A terminal command checked the himalaya email CLI version and listed the first 25 envelopes from the default account. The command succeeded, showing emails dated 2026-12-22 to 2026-12-23 from various senders including banks, cron jobs, and retailers.

## Facts
- himalaya v2.1.0 built for macos aarch64 with features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25
- 25 envelopes listed (IDs 370008-370023 visible), senders include USAA, Fidelity, Polymaker, root, Harbor Freight, Klarna, Smithery
- Task ID: cron:4146a8cc1cca:13534abb802b4bab83c3659640ac5725, duration 1612 ms, status ok, no error

## Concepts
- himalaya email client
- IMAP/JMAP email access
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
