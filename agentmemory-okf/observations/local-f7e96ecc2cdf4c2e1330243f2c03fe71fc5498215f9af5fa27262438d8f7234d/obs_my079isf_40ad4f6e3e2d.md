---
type: CommandRun
title: himalaya email client lists envelopes for default account
description: Ran /opt/homebrew/bin/himalaya --version and envelope list --account default --page-size 25
resource: agentmemory://observation/obs_my079isf_40ad4f6e3e2d
tags: ["himalaya email client", "IMAP/JMAP envelope listing", "macOS Homebrew", "commandrun"]
timestamp: 2026-12-23T14:00:11.103300+00:00
source: agentmemory
session_id: local-f7e96ecc2cdf4c2e1330243f2c03fe71fc5498215f9af5fa27262438d8f7234d
importance: 4
confidence: 1
---
# Summary

The terminal command checked himalaya version and listed the 25 most recent email envelopes for the default account. The client is v2.1.0 on macOS aarch64 with broad protocol support including IMAP, JMAP, and Gmail. The inbox contains a mix of newsletters, verification codes, shipping notices, and promotional emails from late December 2026.

## Facts
- himalaya v2.1.0 installed via Homebrew on macOS aarch64
- Enabled backends: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Envelope list succeeded with status ok, duration 3005ms
- Most recent email ID 370056 from BackerHome subject "Cirvuo : Our First Meeting Camera with Speaker Tracking" dated 2026-12-23 13:57+00:00
- Multiple X verification code emails (IDs 370049-370053) received between 13:14 and 13:20 UTC
- Other senders include SiriusXM, USPS Informed Delivery, Kickstarter Pledges, Substack, Medium Daily Digest, Tractor Supply, CoBacker, Microsoft, U.S. Department of Veterans Affairs

## Concepts
- himalaya email client
- IMAP/JMAP envelope listing
- macOS Homebrew

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
