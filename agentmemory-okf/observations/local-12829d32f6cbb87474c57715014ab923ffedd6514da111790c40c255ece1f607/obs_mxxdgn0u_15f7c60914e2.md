---
type: CommandRun
title: Listed Gmail INBOX envelopes with Himalaya CLI
description: Terminal command queried the gmail account INBOX and returned a table of recent message metadata.
resource: agentmemory://observation/obs_mxxdgn0u_15f7c60914e2
tags: ["Himalaya CLI", "email inbox listing", "Gmail account", "terminal command", "commandrun"]
timestamp: 2026-12-21T14:30:22.350843+00:00
source: agentmemory
session_id: local-12829d32f6cbb87474c57715014ab923ffedd6514da111790c40c255ece1f607
importance: 2
confidence: 1
---
# Summary

The agent ran a Himalaya CLI command to list recent Gmail INBOX envelopes. The command returned metadata only, providing recent sender, subject, date, size, and flag information for triage.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail -m INBOX -s 30 -w 200 2>&1
- Execution succeeded with status ok and no error; duration was 898 ms.
- Output was a terminal table of INBOX envelopes with columns ID, FLAGS, SUBJECT, FROM, DATE, and SIZE.
- The command requested up to 30 messages; the visible/truncated output included IDs from 114834 down to 114817.
- Visible entries included a VoIP.ms low-balance notice, an Ollama Mistral 5 Nano/Flash announcement, an Internxt Christmas promotion, a Tailscale welcome email, Quora digests/suggested spaces, and multiple Re: Hermes Agent replies from davec@mac.com.
- One visible GitHub-related reply was for [walidboulanouar/freefall] Adds Kilo Code gateway provider (PR #2689), from 姜廷瑞, ID 114831.

## Concepts
- Himalaya CLI
- email inbox listing
- Gmail account
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
