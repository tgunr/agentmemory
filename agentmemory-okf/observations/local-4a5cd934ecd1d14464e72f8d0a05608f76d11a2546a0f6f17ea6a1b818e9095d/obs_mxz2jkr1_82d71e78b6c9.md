---
type: CommandRun
title: Gmail inbox envelope list via Himalaya
description: Recent Gmail messages for account gmail, page size 20
resource: agentmemory://observation/obs_mxz2jkr1_82d71e78b6c9
tags: ["Himalaya CLI", "Gmail inbox", "email triage", "commandrun"]
timestamp: 2026-12-22T19:00:15.949782+00:00
source: agentmemory
session_id: local-4a5cd934ecd1d14464e72f8d0a05608f76d11a2546a0f6f17ea6a1b818e9095d
importance: 2
confidence: 1
---
# Summary

The agent listed recent Gmail envelopes using the Himalaya CLI. The command completed successfully and showed recent inbox items, including privacy-law, account-sign-in, marketing, and Hermes Agent thread messages, but the displayed output was truncated.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20
- Status ok, duration 831 ms, no error
- Returned a table of recent envelope IDs from 114913 down to at least 114894
- Visible messages include Termly privacy-law update, Plex new sign-in, Makera CNC builds, Shapr3D terms update, Quora digests, and several Re: Hermes Agent replies from davec@mac.com
- Output was truncated after ID 114894, so the full 20-message page may not be visible

## Concepts
- Himalaya CLI
- Gmail inbox
- email triage

_Importance: 2 · Confidence: 1_
