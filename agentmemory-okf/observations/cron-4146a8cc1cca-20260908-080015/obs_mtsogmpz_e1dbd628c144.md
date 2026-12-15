---
type: CommandRun
title: List email envelopes using himalaya
description: Checking recent email messages via terminal
resource: agentmemory://observation/obs_mtsogmpz_e1dbd628c144
tags: ["CLI email client", "IMAP protocol", "email envelope", "himalaya", "commandrun"]
timestamp: 2026-09-08T13:00:37.498108+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_080015
importance: 2
confidence: 1
---
# Summary

The user listed the most recent email envelopes using the himalaya CLI. The output shows several build failure notifications and some IMAP protocol warnings during the connection.

## Facts
- Command executed: himalaya envelope list --account default
- IMAP warnings detected regarding imap_codec and missing UNSEEN responses
- Recent emails include build failure notifications from Dave Carlton ([tgunr/warp], [tgunr/hermes-agent])

## Concepts
- CLI email client
- IMAP protocol
- email envelope
- himalaya

_Importance: 2 · Confidence: 1_
