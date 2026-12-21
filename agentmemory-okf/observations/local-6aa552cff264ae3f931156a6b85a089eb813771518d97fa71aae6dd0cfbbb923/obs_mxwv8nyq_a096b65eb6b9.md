---
type: CommandRun
title: himalaya envelope list for default and gmail accounts
description: Terminal command listing email envelopes via himalaya CLI
resource: agentmemory://observation/obs_mxwv8nyq_a096b65eb6b9
tags: ["himalaya CLI", "email envelope listing", "IMAP mail client", "cron job notifications", "himalaya メール一覧", "commandrun"]
timestamp: 2026-12-21T06:00:17.234114+00:00
source: agentmemory
session_id: local-6aa552cff264ae3f931156a6b85a089eb813771518d97fa71aae6dd0cfbbb923
importance: 3
confidence: 1
---
# Summary

A terminal command executed himalaya to list 25 email envelopes each from the default and gmail accounts. The default account listing completed successfully, showing recent emails including promotional, shipping, cron job notifications, and account security messages. Output was truncated before the gmail account results could be fully captured.

## Facts
- Tool: terminal, duration: 1790ms, status: ok, no error
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 25 followed by same for --account gmail
- Task ID: cron:4146a8cc1cca:ce6aaaca6ae44ab78093aaac5390c409
- Default account output shows emails ID 369825 down to at least 369812
- Senders include Harbor Freight, FedEx Delivery Manager, IMDb, ROCKLER, PwnCNC, Green Tractor Talk, Northridge Recommendation Posts
- Multiple cron emails from davec@carltontc.com regarding syncoid-runner dataset cleanup (rpool/ROOT/pve-1, dpool, alpha/documentation, beta/zips, beta/3cl, alpha/www)
- Gmail account section header present but output truncated before showing gmail results

## Concepts
- himalaya CLI
- email envelope listing
- IMAP mail client
- cron job notifications
- himalaya メール一覧

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
