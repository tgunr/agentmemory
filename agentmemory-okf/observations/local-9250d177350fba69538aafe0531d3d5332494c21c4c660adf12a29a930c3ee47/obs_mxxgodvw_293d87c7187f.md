---
type: CommandRun
title: Listed Gmail envelopes with himalaya and surfaced billing alerts
description: post_tool_call terminal command using himalaya envelope list for the Gmail account
resource: agentmemory://observation/obs_mxxgodvw_293d87c7187f
tags: ["himalaya CLI", "email envelope listing", "Gmail account", "billing alert", "awk field parsing", "commandrun"]
timestamp: 2026-12-21T16:00:22.604849+00:00
source: agentmemory
session_id: local-9250d177350fba69538aafe0531d3d5332494c21c4c660adf12a29a930c3ee47
importance: 5
confidence: 1
---
# Summary

A terminal command used himalaya to enumerate Gmail envelopes and parsed sender, date, and subject fields. The output contained many messages and notable alerts about Google Cloud billing suspension risk, Google Payments account changes, and a VoIP.ms low balance. The listing was truncated after the first 120 entries.

## Facts
- Ran himalaya envelope list --account gmail --page-size 120 and piped output through awk and sed to show sender, date, and subject, limited to the first 120 entries.
- Most listed messages were dated 2026-12-20 or 2026-12-21 and included repeated replies from davec@mac.com about Hermes Agent plus newsletters and service notifications.
- Google Cloud Platform/Firebase alert stated that billing account 0195AE-0A2C7D-ECD4BC is past due or has invalid payment information and that Project My First Project is at risk of suspension.
- Google Payments alerts stated that DAVID ALAN CARLTON was removed as a Google payments user and that user info changed, with payment receipt notifications also present.
- VoIP.ms showed a low balance notice; the output was truncated after an entry from davec@mac.com.

## Concepts
- himalaya CLI
- email envelope listing
- Gmail account
- billing alert
- awk field parsing

_Importance: 5 · Confidence: 1_
