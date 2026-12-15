---
type: CommandRun
title: List email envelopes via himalaya
description: Retrieving recent email messages from default IMAP account
resource: agentmemory://observation/obs_mtz2wlrv_c39defc45fef
tags: ["IMAP protocol", "CLI email client", "himalaya", "email envelope", "commandrun"]
timestamp: 2026-09-13T00:31:34.455851+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_193052
importance: 2
confidence: 1
---
# Summary

The user executed the himalaya CLI to list recent email envelopes. The output shows several system alerts and service notifications, alongside some IMAP protocol warnings during the connection phase.

## Facts
- Command used: himalaya envelope list --account default
- IMAP warnings observed regarding missing 'text' and 'UNSEEN OK untagged response'
- HIGHESTMODSEQ is 15435460
- Recent emails include notifications from Netdata Cloud, OpenAI, and Dave Carlton

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- email envelope

_Importance: 2 · Confidence: 1_
