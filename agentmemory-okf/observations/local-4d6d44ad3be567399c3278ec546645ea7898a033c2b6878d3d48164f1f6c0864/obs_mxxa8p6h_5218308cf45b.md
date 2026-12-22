---
type: CommandRun
title: Listed Gmail envelopes via himalaya CLI
description: Terminal command listing recent emails from Gmail account
resource: agentmemory://observation/obs_mxxa8p6h_5218308cf45b
tags: ["himalaya email CLI", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T13:00:13.049734+00:00
source: agentmemory
session_id: local-4d6d44ad3be567399c3278ec546645ea7898a033c2b6878d3d48164f1f6c0864
importance: 2
confidence: 1
---
# Summary

A terminal command used himalaya to list the most recent 15 Gmail envelopes, completing successfully in 819ms with exit code 0. The output shows a mix of personal correspondence (repeated "Re: Hermes Agent" threads), newsletters (Ollama, Internxt, Tailscale), and digests (Quora, Nextdoor). No errors occurred during execution.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15
- Exit code: 0, duration: 819ms, status: ok
- Retrieved 15 email envelopes from account "gmail"
- Most recent email: "Mistral 5 Nano and Flash models are now available on Ollama" from Ollama (2026-12-21 11:33+00:00)
- Multiple emails with subject "Re: Hermes Agent" from davec@mac.com dated 2026-12-20 to 2026-12-21
- One unflagged email from Nextdoor Local News about a SWAT deputy shooting

## Concepts
- himalaya email CLI
- Gmail envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
