---
type: CommandRun
title: Cron email inbox search after 2026-12-22 (default + gmail accounts)
description: Scheduled cron job 30431d75... fetched recent envelopes via himalaya CLI
resource: agentmemory://observation/obs_my1yhxxm_9ade6a2158d8
tags: ["himalaya CLI email search", "cron scheduled email monitoring", "inbox envelope listing", "commandrun"]
timestamp: 2026-12-24T19:30:19.786590+00:00
source: agentmemory
session_id: local-1088f65352c9a7ed863383281a663aaa80a36bd640233ae92683d9089e20f1a7
importance: 2
confidence: 1
---
# Summary

A scheduled cron task ran himalaya to list envelope subjects/senders for both configured email accounts filtered to messages after 2026-12-22. The default account returned a mix of security notifications (Robinhood login, USAA biometric, Smithery account details), a PayPal Apple Pay notice, a cron job email, and several promotional messages. The captured output was truncated, so the gmail account results and remainder of the default list are not available.

## Facts
- Tool: terminal running himalaya envelope search with accounts "default" and "gmail"
- Query: "after 2026-12-22", truncated to 230 chars per line
- default account inbox returned emails dated 2026-12-22 through 2026-12-24
- Notable senders: Robinhood (login notice), PayPal (Apple Pay ready), USAA (biometric enrolled), Smithery Security Team, Klarna, davec@carltontc.com cron syncoid-runner, plus promotional mail (Nextdoor, Instagram, VEVOR, Houston Chronicle, Tractor Supply, PlantSnap, KSGadgets)
- Output was truncated mid-list; gmail account results not visible in captured output
- Duration 3255 ms, status ok, no error

## Concepts
- himalaya CLI email search
- cron scheduled email monitoring
- inbox envelope listing

_Importance: 2 · Confidence: 1_
