---
type: CommandRun
title: Himalaya email keyword search across accounts
description: Cron task searching default and Gmail inboxes for urgent/family/billing keywords
resource: agentmemory://observation/obs_mxxvof2p_0638e42efc3a
tags: ["himalaya CLI", "email envelope search", "keyword filtering", "cron job", "commandrun"]
timestamp: 2026-12-21T23:00:18.385921+00:00
source: agentmemory
session_id: local-638237e15af68729864c08e8b4bcc662c7245719e746c70fdcd58bcba6a8c40f
importance: 4
confidence: 1
---
# Summary

A scheduled cron task ran himalaya CLI to scan two email accounts for actionable or family-related messages using a broad keyword grep. The search surfaced FedEx shipping notifications, a Google Cloud billing past-due alert requiring action, and a Quora Digest personal email, indicating mixed work and personal urgency signals.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope list for accounts "default" and "gmail" with page-size 60
- Keyword filter matched: manager, boss, mom, dad, sister, brother, wife, family, deadline, due, urgent, action, invoice, contract, reply, question, please
- Default account results: 2 FedEx Delivery Manager shipment emails dated 2026-12-21 and 2026-12-20
- Gmail account results: Google Cloud Platform billing past-due alert (2026-12-21 07:00-08:00) and Quora Digest email about boss/resignation (2026-12-21 08:37+00:00)
- Exit code 0, no error, duration 2093ms, task ID cron:4146a8cc1cca:81f4465a127649bba20a1e9d9c017c81

## Concepts
- himalaya CLI
- email envelope search
- keyword filtering
- cron job

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
