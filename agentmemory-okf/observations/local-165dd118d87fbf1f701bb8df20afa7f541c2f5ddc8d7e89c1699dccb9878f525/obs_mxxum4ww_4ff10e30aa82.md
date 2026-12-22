---
type: CommandRun
title: Himalaya email envelope search across default and gmail accounts
description: Searched emails dated 2026-12-21 using himalaya CLI
resource: agentmemory://observation/obs_mxxum4ww_4ff10e30aa82
tags: ["himalaya email CLI", "email envelope search", "cron syncoid monitoring", "commandrun"]
timestamp: 2026-12-21T22:30:32.288671+00:00
source: agentmemory
session_id: local-165dd118d87fbf1f701bb8df20afa7f541c2f5ddc8d7e89c1699dccb9878f525
importance: 4
confidence: 1
---
# Summary

A terminal command searched email envelopes for two himalaya accounts on 2026-12-21. The default account returned syncoid cron jobs and various service emails; the command succeeded but output was truncated before showing gmail results.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope search for accounts "default" and "gmail" with date filter 2026-12-21, page-size 100
- Command completed successfully with status ok, no error, duration 2310ms
- Default account results included cron syncoid-runner jobs, FedEx, MuseHub, Ollama, Robinhood, USAA, and Sanoid/Syncoid monitoring emails
- Output was truncated; gmail account results were not fully visible

## Concepts
- himalaya email CLI
- email envelope search
- cron syncoid monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
