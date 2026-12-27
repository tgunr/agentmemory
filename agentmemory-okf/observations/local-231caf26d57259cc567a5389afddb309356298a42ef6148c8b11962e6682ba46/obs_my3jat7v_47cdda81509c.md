---
type: CommandRun
title: Read Facebook security alert emails via himalaya
description: Terminal command checked two email accounts for message IDs 370261 and 115061
resource: agentmemory://observation/obs_my3jat7v_47cdda81509c
tags: ["himalaya email client", "Facebook login alert", "email security notification", "commandrun"]
timestamp: 2026-12-25T22:00:25.195315+00:00
source: agentmemory
session_id: local-231caf26d57259cc567a5389afddb309356298a42ef6148c8b11962e6682ba46
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya email client to read two messages, one from the default account and one from Gmail. Both were identical Facebook security alert emails notifying Dave Carlton of a login near Conroe, Texas on a new iPhone device. The command executed successfully, returning the full email headers and body text for review.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 370261 and --account gmail 115061
- Both messages are Facebook security alerts about a login near Conroe, TX on a new device (Facebook for iPhone)
- Email dates: Fri, 25 Dec 2026 12:37:47 -0800; From: Facebook <security@facebookmail.com>
- Recipients: davec@mac.com (default account) and davec@polymicro.net (gmail account)
- Command completed successfully with status ok and no error message

## Concepts
- himalaya email client
- Facebook login alert
- email security notification

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
