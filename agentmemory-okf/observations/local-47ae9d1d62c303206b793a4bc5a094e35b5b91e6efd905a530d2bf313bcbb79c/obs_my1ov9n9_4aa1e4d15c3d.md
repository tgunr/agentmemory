---
type: CommandRun
title: Search emails for USAA messages via himalaya
description: Cron task listing recent USAA-related envelopes
resource: agentmemory://observation/obs_my1ov9n9_4aa1e4d15c3d
tags: ["email search", "himalaya CLI", "USAA bank alerts", "commandrun"]
timestamp: 2026-12-24T15:00:45.333073+00:00
source: agentmemory
session_id: local-47ae9d1d62c303206b793a4bc5a094e35b5b91e6efd905a530d2bf313bcbb79c
importance: 3
confidence: 1
---
# Summary

A cron task searched the default himalaya email account for USAA messages and returned four matching envelopes. Three are debit alerts on the USAA bank account spanning Dec 23-24, and one is a holiday-season security advisory from the USAA CEO.

## Facts
- Found 4 USAA emails: 3 debit alerts and 1 holiday security message from CEO Juan C. Andrade
- Debit alerts: IDs 370127 (Dec 24 08:51 UTC), 370102 (Dec 23 20:51 UTC), 370023 (Dec 23 08:29 UTC)
- Holiday security email ID 370116 from Juan C. Andrade, USAA CEO, sent Dec 23 18:01 CST
- Command used: himalaya envelope list --account default --page-size 200 piped through grep -i USAA

## Concepts
- email search
- himalaya CLI
- USAA bank alerts

_Importance: 3 · Confidence: 1_
