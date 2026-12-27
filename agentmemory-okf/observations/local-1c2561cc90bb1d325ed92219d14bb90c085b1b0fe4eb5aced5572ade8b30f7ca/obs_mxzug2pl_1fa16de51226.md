---
type: CommandRun
title: Listed Junk mailbox emails via himalaya CLI
description: Ran terminal command to enumerate junk folder messages
resource: agentmemory://observation/obs_mxzug2pl_1fa16de51226
tags: ["himalaya email CLI", "junk mailbox listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T08:01:21.849757+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 3
confidence: 1
---
# Summary

A terminal command used himalaya to list messages in the default account's Junk mailbox, returning a formatted table of roughly 25 emails. The command completed successfully in 1243ms, displaying sender, subject, date, and size for each junk message, mostly commercial or spam content from late December 2026.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -m Junk --page-size 25
- Tool: terminal, status: ok, duration: 1243ms, no error
- Output is a table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- All listed emails carry the * flag; message IDs span 267717 to 267731
- Dates range from 2026-12-22 to 2026-12-23; subjects are marketing/spam (e.g., Temu, Fabletics, Omaha Steaks)

## Concepts
- himalaya email CLI
- junk mailbox listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
