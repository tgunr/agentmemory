---
type: CommandRun
title: Read Canva subscription email via himalaya CLI
description: Terminal command read email message 370253 from default account
resource: agentmemory://observation/obs_my3lg5bp_d8b3490dd331
tags: ["himalaya", "email CLI client", "terminal command execution", "commandrun"]
timestamp: 2026-12-25T23:00:33.397690+00:00
source: agentmemory
session_id: local-affc664f25132e3ca235314869e8c167d3b46575f8d00ab8c98bc95f6007bbd5
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya email client to read message 370253, revealing a Canva notification that a Pro trial is converting to a paid monthly subscription on December 30, 2026. The command completed successfully with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya message read 370253 --account default
- Email from Canva <no-reply@canva.com> to davec@mac.com
- Subject: Reminder: Your Canva Pro subscription is about to begin
- Canva Pro Monthly subscription starts December 30, 2026 at $18.00/month
- Command exit code 0, duration 1391 ms, no error

## Concepts
- himalaya
- email CLI client
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
