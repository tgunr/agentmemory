---
type: CommandRun
title: List recent Gmail email headers via himalaya CLI
description: Terminal command listing 20 envelopes from gmail account
resource: agentmemory://observation/obs_my13extm_8cdd0d7b6f68
tags: ["himalaya email CLI", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-24T05:00:11.578171+00:00
source: agentmemory
session_id: local-88a49b9729565514a23d6813f10bdd8ca4f5dfc46539cadb1f1dc2ee9cfec081
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command using the himalaya CLI to list the 20 most recent Gmail email envelopes. The command completed successfully in 1657 ms and returned a formatted table of message headers including IDs, subjects, senders, dates, and sizes.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail -s 20 2>1 | tail -40
- Tool: terminal, duration: 1657 ms, status: ok, no error
- Task ID: cron:4146a8cc1cca:ab0e61bd172b4eebb3f4da82a7b1f1ed
- Output table shows email ID, flags, subject, from, date, and size for 20 messages
- Sample subjects include Re: Hermes Agent, The Daily Ground Dec 23rd, Show Me Your Notebooks

## Concepts
- himalaya email CLI
- Gmail envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
