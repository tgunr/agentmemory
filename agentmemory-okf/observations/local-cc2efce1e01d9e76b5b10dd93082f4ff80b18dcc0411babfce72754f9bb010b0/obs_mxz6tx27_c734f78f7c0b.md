---
type: CommandRun
title: List recent emails via himalaya CLI
description: terminal command enumerated 30 envelopes from the default mail account
resource: agentmemory://observation/obs_mxz6tx27_c734f78f7c0b
tags: ["himalaya email CLI", "envelope list", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T21:00:16.927451+00:00
source: agentmemory
session_id: local-cc2efce1e01d9e76b5b10dd93082f4ff80b18dcc0411babfce72754f9bb010b0
importance: 3
confidence: 1
---
# Summary

A terminal command listed recent email envelopes using the himalaya CLI for the default account with a page size of 30. The command completed successfully and returned a table of message metadata including ID, subject, sender, date, and size. Output was truncated by tail, so the full list beyond roughly 17 envelopes is not captured.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 30 2>& | tail -50
- Tool: terminal, status ok, no error, duration 1190 ms
- Task ID: cron:4146a8cc1cca:260a1e1ddc8f4b37b1d3a99b78517c34, tool call ID: call_d672602f1e2865a14a18473e
- Output truncated; visible envelope IDs range from 370000 down to about 369984
- Senders include LM Studio, MoreBeer!, KSGadgets, Subquadratic, Houston Chronicle, Humanoids Daily, ROCKLER, Kickstarter Pledges, PlantSnap, TurboTax, Kickstargogo, TMDB, Brian Roemmele Report, Military Star, 23andMe
- Message dates cluster around 2026-12-22; sizes range from ~20 KiB to ~126 KiB

## Concepts
- himalaya email CLI
- envelope list
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
