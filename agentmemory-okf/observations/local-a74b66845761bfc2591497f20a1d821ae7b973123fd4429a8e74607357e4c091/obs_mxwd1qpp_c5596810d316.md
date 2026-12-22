---
type: CommandRun
title: Read low-balance email from VoIP.ms via himalaya CLI
description: Terminal command read Gmail message 114801 showing VoIP.ms account 581289 balance at $9.22
resource: agentmemory://observation/obs_mxwd1qpp_c5596810d316
tags: ["CLI email retrieval", "himalaya email client", "VoIP balance notification", "commandrun"]
timestamp: 2026-12-20T21:31:01.117039+00:00
source: agentmemory
session_id: local-a74b66845761bfc2591497f20a1d821ae7b973123fd4429a8e74607357e4c091
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to read email message 114801 from the Gmail account. The message was a VoIP.ms low-balance notification stating account 581289 fell below $10 with a current balance of $9.22, including a payment link. The command completed successfully in 686ms.

## Facts
- Executed: /opt/homebrew/bin/himalaya message read --account gmail 114801 2>&1 | head -40
- Exit code 0, duration 686ms, no error
- Email from VoIP.ms <noreply@voip.ms> to davec@polymicro.net, subject "VoIP.ms - Low Balance"
- Account 581289 balance dropped below $10; current balance $9.22
- Payment refill link: https://voip.ms/payment

## Concepts
- CLI email retrieval
- himalaya email client
- VoIP balance notification

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
