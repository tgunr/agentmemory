---
type: Error
title: Gmail connector fetch emails failed - connection required
description: Post-tool-call observation for connectors__gmail__FETCH_EMAILS returning CONNECTION_REQUIRED
resource: agentmemory://observation/obs_my079x4i_a0c91e51c31c
tags: ["Gmail connector", "OAuth connection required", "Email fetching", "Authentication error", "error"]
timestamp: 2026-12-23T14:00:29.682237+00:00
source: agentmemory
session_id: local-110f57d629d55910ea800db87fedd0b011fb96e375ca4f28f0b65878edb19ff6
importance: 5
confidence: 1
---
# Summary

A cron-triggered tool call attempted to fetch important Gmail emails but failed because the Gmail connector was not connected. The CONNECTION_REQUIRED error instructs the user to open the provided connect URL to authorize the app, then retry the call. No emails were retrieved.

## Facts
- Tool: connectors__gmail__FETCH_EMAILS, error code CONNECTION_REQUIRED, message "Connect this app to continue."
- Connector: gmail, connection_id: ca_09LmfkudKccg, family: product
- Connect URL: https://portal.nousresearch.com/connect/Te-81XtmN6EbiZ2D6zyAQ5tI
- Query: in:inbox after:2026/12/20 {is:important is:starred urgent overdue deadline "due today" "action required"} -category:promotions -category:social
- Duration: 1755ms, success_count: 0, error_count: 1, total_count: 1
- Task ID: cron:a9b330e497a5:1983e55f90c544d9ae73f27f545c541f

## Concepts
- Gmail connector
- OAuth connection required
- Email fetching
- Authentication error

_Importance: 5 · Confidence: 1_
