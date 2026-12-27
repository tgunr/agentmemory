---
type: CommandRun
title: Read VoIP.ms low balance email via himalaya CLI
description: Terminal command read Gmail message 114990 about account balance dropping below $10
resource: agentmemory://observation/obs_my2hsqz1_d0562a8e7df4
tags: ["himalaya CLI", "email reading", "VoIP balance notification", "compte VoIP solde bas", "commandrun"]
timestamp: 2026-12-25T04:30:36.685973+00:00
source: agentmemory
session_id: local-8b50be3df7bde216bbde3d3138fdcf287dd6f31320fd4b46a1a190a181561b8a
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to read Gmail message 114990, revealing a VoIP.ms low balance notification. The email warns that account 581289 has fallen to $9.21 and provides a payment link to refill the balance.

## Facts
- Command: /opt/homebrew/bin/himalaya message read 114990 --account gmail | head -30
- Email from VoIP.ms (noreply@voip.ms) to davec@polymicro.net
- Subject: VoIP.ms - Low Balance
- Account 581289 balance dropped to $9.21, below the $10 threshold
- Payment link: https://voip.ms/payment
- Date: Thu, 24 Dec 2026 09:19:49 -0500
- Command completed successfully with exit code 0

## Concepts
- himalaya CLI
- email reading
- VoIP balance notification
- compte VoIP solde bas

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
