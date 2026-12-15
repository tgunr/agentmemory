---
type: CommandRun
title: List Himalaya email envelopes
description: Running himalaya envelope list command
resource: agentmemory://observation/obs_mtqf1crf_dca4e07728e8
tags: ["IMAP protocol", "CLI email client", "imap_codec", "unsolicited response", "commandrun"]
timestamp: 2026-09-06T23:01:15.862540+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_180058
importance: 2
confidence: 1
---
# Summary

The user listed the most recent email envelopes using the Himalaya CLI. The output reveals some IMAP protocol warnings in the logs and a list of email subjects, including several CI/CD failure notifications.

## Facts
- Command executed: himalaya envelope list --account default
- IMAP warnings detected regarding missing text rectification and unsolicited HIGHESTMODSEQ responses
- List contains recent emails including notifications from Dave Carlton regarding [tgunr/hermes-agent] run failures

## Concepts
- IMAP protocol
- CLI email client
- imap_codec
- unsolicited response

_Importance: 2 · Confidence: 1_
