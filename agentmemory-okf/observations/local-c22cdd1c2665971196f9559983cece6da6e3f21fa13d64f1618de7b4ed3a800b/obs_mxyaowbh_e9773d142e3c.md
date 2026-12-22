---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Filtered emails from 2026-12-21 to 2026-12-22 using shell pipeline
resource: agentmemory://observation/obs_mxyaowbh_e9773d142e3c
tags: ["himalaya CLI", "email envelope listing", "shell pipeline (grep, awk)", "cron task", "commandrun"]
timestamp: 2026-12-22T06:00:34.973145+00:00
source: agentmemory
session_id: local-c22cdd1c2665971196f9559983cece6da6e3f21fa13d64f1618de7b4ed3a800b
importance: 3
confidence: 1
---
# Summary

A terminal command ran the himalaya CLI to list Gmail email envelopes, piping output through grep and awk to extract subject, sender, and date for messages on December 21-22, 2026. The command completed successfully in 941ms with no errors, returning multiple email records including threads about Hermes Agent and newsletters. This appears to be part of a recurring cron-based email monitoring or ingestion workflow.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60
- Filtered output with grep -E "2026-12-2[12]" and awk -F'┆' to show subject, sender, date
- Command executed as cron task ID: cron:4146a8cc1cca:28ba27d02c2d42d9a65be265b4aeccd1
- Duration: 941ms, status: ok, no error
- Senders observed: davec@mac.com, Ground News, WebCatalog Inc, MyMiniFactory, Quora Digest
- Date range covered: 2026-12-21 and 2026-12-22 with timezone offsets (-06:00 and +00:00)

## Concepts
- himalaya CLI
- email envelope listing
- shell pipeline (grep, awk)
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
