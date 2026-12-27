---
type: CommandRun
title: List email envelopes via himalaya CLI
description: Ran himalaya envelope list for default and gmail accounts
resource: agentmemory://observation/obs_my14hmpu_fd6b6ed58567
tags: ["himalaya CLI", "email envelope listing", "terminal command", "awk text parsing", "commandrun"]
timestamp: 2026-12-24T05:30:16.770934+00:00
source: agentmemory
session_id: local-f2f12defcd771b8b19a5d9753f018d0adff66f550c3ba3fd6905f00a8dad4faf
importance: 3
confidence: 1
---
# Summary

A terminal command executed the himalaya CLI to list recent email envelopes from two accounts (default and gmail), piping output through awk to extract formatted date, sender, and subject fields. The command completed successfully in 1633ms, returning a mix of personal emails, cron job notifications, and promotional messages.

## Facts
- Tool: terminal; binary: /opt/homebrew/bin/himalaya envelope list
- Accounts queried: default and gmail; flags: --page-size 60 --page 1
- Output parsed with awk using '┆' delimiter to extract date, sender, subject
- Status: ok, is_error: false, duration_ms: 1633
- task_id: cron:4146a8cc1cca:8431dc00c8874037866d05791643e8b0
- Output includes cron notifications from davec@carltontc.com and various newsletters/promotional emails

## Concepts
- himalaya CLI
- email envelope listing
- terminal command
- awk text parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
