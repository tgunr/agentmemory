---
type: CommandRun
title: List email envelopes via himalaya CLI
description: Ran himalaya envelope list on page 2 with page size 100
resource: agentmemory://observation/obs_my39nq7h_1af2ffa73b5a
tags: ["himalaya email CLI", "email envelope listing", "syncoid cron jobs", "Proxmox VE backup notifications", "commandrun"]
timestamp: 2026-12-25T17:30:31.661680+00:00
source: agentmemory
session_id: local-1e36cc02679216d8454b30a6dc688a90d78a7e3ec989fbba286098def1a96695
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list email envelopes using the himalaya CLI tool, specifically page 2 of 100 items for the default account. The output displays a table of recent emails with IDs, subjects, senders, and partial dates, including both personal correspondence and automated cron notifications from a Proxmox VE system running syncoid-runner jobs.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account default --page 2 --page-size 100
- Command piped through sed -n '5,70p' and cut -c1-180 to truncate output
- Status: ok, duration: 1828ms, no error
- Output includes emails from Instagram, ChatGPT, USPS, Medium, Tractor Supply, Kickstarter, Readwise, and others
- Multiple cron job emails from davec@carltontc.com for syncoid-runner on datasets beta/design, rpool/ROOT/pve-1, alpha/sources, alpha/data, beta/ai, alpha/work
- Email IDs visible range from 370128 to 370148 on page 2
- Output was truncated in the tool result

## Concepts
- himalaya email CLI
- email envelope listing
- syncoid cron jobs
- Proxmox VE backup notifications

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
