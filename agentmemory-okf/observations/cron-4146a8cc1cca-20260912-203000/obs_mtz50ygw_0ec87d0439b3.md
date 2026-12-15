---
type: CommandRun
title: List email envelopes using himalaya
description: Retrieving recent emails via terminal command
resource: agentmemory://observation/obs_mtz50ygw_0ec87d0439b3
tags: ["imap client", "email envelopes", "CLI email client", "himalaya", "commandrun"]
timestamp: 2026-09-13T01:30:56.759979+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_203000
importance: 2
confidence: 1
---
# Summary

The user executed a command to list the 5 most recent email envelopes using the himalaya CLI. The command returned a table of recent messages but also revealed some IMAP protocol warnings from the client.

## Facts
- Command used: himalaya envelope list --account default --page-size 5
- IMAP client warnings present regarding unsolicited HIGHESTMODSEQ and missing UNSEEN status
- Recent emails include PayPal notification, Ground News, and Hermes-agent run failure notification

## Concepts
- imap client
- email envelopes
- CLI email client
- himalaya

_Importance: 2 · Confidence: 1_
