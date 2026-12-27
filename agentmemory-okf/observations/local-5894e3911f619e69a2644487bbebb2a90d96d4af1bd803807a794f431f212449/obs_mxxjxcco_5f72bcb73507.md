---
type: CommandRun
title: Read USAA deposit email via himalaya CLI
description: Terminal command read email message 369837 from default account
resource: agentmemory://observation/obs_mxxjxcco_5f72bcb73507
tags: ["himalaya CLI", "email retrieval", "terminal command", "commandrun"]
timestamp: 2026-12-21T17:31:19.368952+00:00
source: agentmemory
session_id: local-5894e3911f619e69a2644487bbebb2a90d96d4af1bd803807a794f431f212449
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email client to read message 369837 from the default account. The output is a USAA Federal Savings Bank deposit notification for $2,097.00 sent to davec@mac.com on December 21, 2026. The command completed successfully with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 369837
- Exit code: 0, status: ok, duration: 1134 ms
- Email from USAA <USAA.customer.service@mailcenter.usaa.com> to davec@mac.com
- Subject: Deposit to Your Bank Account
- Deposit of $2,097.00 to account ending ...5479, dated 12/21/26
- Message date: Mon, 21 Dec 2026 10:46:16 +0000

## Concepts
- himalaya CLI
- email retrieval
- terminal command

_Importance: 3 · Confidence: 1_
