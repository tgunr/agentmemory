---
type: CommandRun
title: List email envelopes via Himalaya CLI
description: Running himalaya envelope list for 2026-09-09
resource: agentmemory://observation/obs_mtuemqnt_ee1ad71772b0
tags: ["Himalaya CLI", "IMAP protocol", "email envelope", "JSON output", "commandrun"]
timestamp: 2026-09-09T18:00:58.740191+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_130027
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list email envelopes for a specific date using the Himalaya CLI. The output contains both JSON-formatted email metadata and several IMAP protocol warnings regarding missing text and unsolicited status responses.

## Facts
- Command used: himalaya envelope list --account default -o json date 2026-09-09
- The command output included several IMAP-related warnings from imap_codec and imap_client
- Retrieved 10 email envelopes for the specified date
- Emails include subjects from VEVOR, Total Phase, Quora Digest, Netdata Cloud, and xTool
- Recipient email address is davec@polymicro.net

## Concepts
- Himalaya CLI
- IMAP protocol
- email envelope
- JSON output

_Importance: 2 · Confidence: 1_
