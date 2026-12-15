---
type: CommandRun
title: List Himalaya email envelopes
description: Querying imap envelopes via himalaya CLI
resource: agentmemory://observation/obs_mtu0p99y_e4ca8bf7ca11
tags: ["IMAP protocol", "email client", "himalaya CLI", "JSON output", "commandrun"]
timestamp: 2026-09-09T11:31:01.553665+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_063029
importance: 2
confidence: 1
---
# Summary

The user executed a command to list email envelopes using the himalaya CLI. The command returned several recent emails along with some IMAP protocol warnings related to task resolution and response parsing.

## Facts
- Command used: himalaya envelope list --account default -o json
- The output contains JSON representations of emails from 2026-09-08 and 2026-09-09
- IMAP client logs show warnings regarding missing UNSEEN OK untagged responses and rectified text
- Email IDs retrieved: 112129, 112124, 112112

## Concepts
- IMAP protocol
- email client
- himalaya CLI
- JSON output

_Importance: 2 · Confidence: 1_
