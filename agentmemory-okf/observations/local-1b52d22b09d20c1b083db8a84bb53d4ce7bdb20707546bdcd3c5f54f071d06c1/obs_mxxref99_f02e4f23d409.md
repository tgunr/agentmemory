---
type: CommandRun
title: Read two Google Payments emails via himalaya CLI
description: Terminal command read messages 114846 and 114845 from gmail account
resource: agentmemory://observation/obs_mxxref99_f02e4f23d409
tags: ["email retrieval", "himalaya CLI", "Google Payments notifications", "commandrun"]
timestamp: 2026-12-21T21:00:33.597589+00:00
source: agentmemory
session_id: local-1b52d22b09d20c1b083db8a84bb53d4ce7bdb20707546bdcd3c5f54f071d06c1
importance: 2
confidence: 1
---
# Summary

A terminal command retrieved and displayed the first 40 lines of two emails from Google Payments using the himalaya CLI. The emails concern a Google Payments profile (ID 2358-4140-4552) for DAVID ALAN CARLTON, one notifying of removal as a payments user and the other notifying of user info changes with Admin permissions granted.

## Facts
- Message 114846: Google Payments notification that user was removed as a payments user for DAVID ALAN CARLTON, sent to davec@polymicro.net
- Message 114845: Google Payments notification that user info changed, sent to davec@carltontc.com; new contact info Dave Carlton, new permissions Admin, new email preferences All payments email
- Both emails reference Payments profile ID: 2358-4140-4552
- Command used /opt/homebrew/bin/himalaya message read --account gmail and completed with exit_code 0, no errors

## Concepts
- email retrieval
- himalaya CLI
- Google Payments notifications

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
