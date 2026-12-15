---
type: CommandRun
title: List email envelopes via Himalaya
description: Executing himalaya envelope list command
resource: agentmemory://observation/obs_mtt3gn3g_6794bcb80b81
tags: ["IMAP protocol", "CLI email client", "himalaya", "email envelopes", "commandrun"]
timestamp: 2026-09-08T20:00:32.222769+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_150007
importance: 2
confidence: 1
---
# Summary

The user ran a terminal command to list the most recent 30 email envelopes using the Himalaya CLI. The output shows several recent notifications, including technical alerts and forum summaries, while also revealing some IMAP protocol warnings.

## Facts
- Command used: himalaya envelope list --account default -s 30
- IMAP warnings observed regarding missing text in response and unsolicited HIGHESTMODSEQ status
- Recent emails include subjects about Maker Forums, Kimi K3, Gemini 3.8 Flash, and various CI/CD failures ([tgunr/hermes-agent], [tgunr/warp])
- Email IDs range from approximately 112085 to 112121 in the displayed snippet

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- email envelopes

_Importance: 2 · Confidence: 1_
