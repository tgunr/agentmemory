---
type: CommandRun
title: Gmail FETCH_EMAILS failed - connection required
description: connectors__gmail__FETCH_EMAILS returned CONNECTION_REQUIRED error
resource: agentmemory://observation/obs_my079x32_fe92cb49dfd4
tags: ["Gmail connector", "OAuth connection required", "connectors__gmail__FETCH_EMAILS", "email fetch", "commandrun"]
timestamp: 2026-12-23T14:00:29.630902+00:00
source: agentmemory
session_id: local-110f57d629d55910ea800db87fedd0b011fb96e375ca4f28f0b65878edb19ff6
importance: 5
confidence: 1
---
# Summary

A scheduled cron task attempted to fetch Gmail emails matching important, urgent, or starred criteria but failed because the Gmail connector was not connected. The error instructs the user to open the provided connection URL to authorize access, then retry the call. No emails were retrieved.

## Facts
- Tool: connectors__gmail__FETCH_EMAILS
- Error code: CONNECTION_REQUIRED, connector: gmail, family: product
- Connection ID: ca_09LmfkudKccg
- Connect URL provided in error hint for user authorization
- Query: Gmail inbox search after 2026/12/20 for important/starred/urgent emails, excluding promotions and social categories
- Max results: 20, duration: 1689 ms
- Task ID: cron:a9b330e497a5:1983e55f90c544d9ae73f27f545c541f

## Concepts
- Gmail connector
- OAuth connection required
- connectors__gmail__FETCH_EMAILS
- email fetch

_Importance: 5 · Confidence: 1_
