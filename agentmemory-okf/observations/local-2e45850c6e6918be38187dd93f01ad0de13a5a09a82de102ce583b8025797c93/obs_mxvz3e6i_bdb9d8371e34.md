---
type: CommandRun
title: List email envelopes with himalaya CLI
description: Ran himalaya envelope list --account default --page-size 60
resource: agentmemory://observation/obs_mxvz3e6i_bdb9d8371e34
tags: ["himalaya CLI", "email envelope listing", "cron job notifications", "commandrun"]
timestamp: 2026-12-20T15:00:23.562558+00:00
source: agentmemory
session_id: local-2e45850c6e6918be38187dd93f01ad0de13a5a09a82de102ce583b8025797c93
importance: 3
confidence: 1
---
# Summary

Executed a terminal command to list the most recent email envelopes using the himalaya CLI against the default account. The command succeeded and returned a formatted table of roughly 60 messages with metadata such as sender, subject, date, and size, including both personal emails and system cron notifications. No errors were encountered.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60 2>& | tail -62
- Status: ok, duration 1002 ms, no error
- Task ID: cron:4146a8cc1cca:9160e4edf5834e80b9193134a469bf9c
- Output is a table of email envelopes with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Recent messages include VA appointment, Perplexity ToS update, Harbor Freight offer, Kickstarter pledge, and cron job notifications from davec@carltontc.com

## Concepts
- himalaya CLI
- email envelope listing
- cron job notifications

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
