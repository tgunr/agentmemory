---
type: CommandRun
title: List Himalaya envelopes
description: Querying email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mty6qzzj_6d7a4eda496d
tags: ["CLI email client", "IMAP protocol", "JSON output", "himalaya", "commandrun"]
timestamp: 2026-09-12T09:31:25.224432+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_043046
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to list recent email envelopes using the himalaya CLI. The command returned JSON data for two recent emails despite several IMAP protocol warnings in the stderr stream.

## Facts
- Command: himalaya envelope list --account default -o json after 2026-09-11
- Retrieved 2 email envelopes from 2026-09-12
- Envelope 112192: Meshy is now on mobile! (no-reply@news.meshy.ai)
- Envelope 112191: Did you retire early and regret it? (agingwithanattitude-space@quora.com)
- IMAP client warnings observed regarding missing text and unsolicited HIGHESTMODSEQ responses

## Concepts
- CLI email client
- IMAP protocol
- JSON output
- himalaya

_Importance: 2 · Confidence: 1_
