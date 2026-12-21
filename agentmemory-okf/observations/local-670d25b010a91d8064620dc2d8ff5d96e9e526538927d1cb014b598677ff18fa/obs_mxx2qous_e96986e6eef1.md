---
type: CommandRun
title: Himalaya Gmail envelope list executed
description: Listed 20 recent emails from Gmail via terminal
resource: agentmemory://observation/obs_mxx2qous_e96986e6eef1
tags: ["himalaya CLI", "email envelope listing", "Gmail IMAP", "command line email client", "commandrun"]
timestamp: 2026-12-21T09:30:15.508345+00:00
source: agentmemory
session_id: local-670d25b010a91d8064620dc2d8ff5d96e9e526538927d1cb014b598677ff18fa
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list Gmail email envelopes with a page size of 20. The command completed successfully in 789ms, returning a formatted table showing recent messages, with a notable concentration of "Re: Hermes Agent" replies from davec@mac.com alongside newsletters and service notifications.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20
- Tool: terminal; status: ok; duration: 789ms
- Task ID: cron:4146a8cc1cca:a7080c9253f94a86b07240b8396f31f4
- Output table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Multiple "Re: Hermes Agent" emails from davec@mac.com appeared in the list
- Other senders included Quora Digest, Team Tailscale, Nextdoor Local News, MyMiniFactory, Kilo Code

## Concepts
- himalaya CLI
- email envelope listing
- Gmail IMAP
- command line email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
