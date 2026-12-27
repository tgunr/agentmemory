---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran himalaya envelope list --account gmail --page-size 20
resource: agentmemory://observation/obs_mxxulp4h_95edcb90d2a1
tags: ["himalaya CLI", "email envelope listing", "Gmail account", "commandrun"]
timestamp: 2026-12-21T22:30:11.825057+00:00
source: agentmemory
session_id: local-165dd118d87fbf1f701bb8df20afa7f541c2f5ddc8d7e89c1699dccb9878f525
importance: 2
confidence: 1
---
# Summary

A terminal command used himalaya to list 20 email envelopes from a Gmail account. The command completed successfully in 693ms with no errors, returning a table of recent messages including senders, subjects, dates, and sizes.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20 2>&1 | head -40
- Tool: terminal, duration 693ms, status ok, error_message null
- task_id: cron:4146a8cc1cca:232bb1b87ce745c9ba2da1cb8b3b6cb2
- Output includes emails from MyMiniFactory, davec@mac.com, Quora Digest, Starlink, Google AI Studio, Nextdoor, Link
- Most recent email ID 114869 from MyMiniFactory dated 2026-12-21 22:06+00:00, size 31.27 KiB

## Concepts
- himalaya CLI
- email envelope listing
- Gmail account

_Importance: 2 · Confidence: 1_
