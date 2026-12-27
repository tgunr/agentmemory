---
type: CommandRun
title: List emails via himalaya CLI
description: Ran himalaya envelope list to view recent emails
resource: agentmemory://observation/obs_my35cxp6_ed5902beeb60
tags: ["himalaya email CLI", "email envelope listing", "commandrun"]
timestamp: 2026-12-25T15:30:09.690041+00:00
source: agentmemory
session_id: local-563be04292928b717cba6eac540852f7ca0523fbb849321a7b0f2e696dcd11be
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list recent emails using the himalaya CLI email client. The command succeeded and returned a paginated table of emails, mostly Christmas promotional messages and system cron notifications, providing visibility into the user's inbox state.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account default --page-size 40 | tail -60
- Command completed successfully in 1708ms with no errors
- Output shows email entries from IDs 370226 to 370239 with subjects, senders, dates, and sizes
- Many emails are Christmas-themed promotional messages from retailers like Robinhood, Harbor Freight, Tractor Supply, NexusTrade, HOZO
- Cron notifications from root@pve regarding syncoid-runner datasets are present
- Task ID: cron:4146a8cc1cca:60244894ccf9474fa2e8469d3498c7f9

## Concepts
- himalaya email CLI
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
