---
type: CommandRun
title: Read Gmail message via himalaya CLI showing Google Payments removal
description: Terminal command read email 114846 from Gmail account
resource: agentmemory://observation/obs_mxxwri01_27461c690d1d
tags: ["himalaya CLI email retrieval", "Google Payments profile removal notification", "commandrun"]
timestamp: 2026-12-21T23:30:41.761110+00:00
source: agentmemory
session_id: local-78c0f1158d9a4d7e294289aec3bcef30de62f8fd8a8a443998edf147424e8632
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to read Gmail message 114846, returning a Google Payments service announcement that the recipient was removed from payments profile DAVID ALAN CARLTON (ID 2358-4140-4552). The change was initiated by Google Payments, and the command exited successfully.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account gmail 114846 2&>1 | head -50
- Email from Google Payments notifying davec@polymicro.net was removed as a payments user for DAVID ALAN CARLTON
- Payments profile ID: 2358-4140-4552; change made by Google Payments
- Command completed successfully with exit code 0 in 707 ms

## Concepts
- himalaya CLI email retrieval
- Google Payments profile removal notification

_Importance: 3 · Confidence: 1_
