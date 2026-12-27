---
type: CommandRun
title: Himalaya unread email listing failed due to invalid argument
description: Attempted to list unread envelopes for default and gmail accounts
resource: agentmemory://observation/obs_mxz2jrfy_9a4adc35f6de
tags: ["himalaya CLI", "email filtering", "CLI argument syntax", "commandrun"]
timestamp: 2026-12-22T19:00:24.622173+00:00
source: agentmemory
session_id: local-4a5cd934ecd1d14464e72f8d0a05608f76d11a2546a0f6f17ea6a1b818e9095d
importance: 3
confidence: 1
---
# Summary

The scheduled task attempted to fetch unread emails from both the default and gmail accounts using himalaya, but used an invalid 'unread' positional argument. The CLI requires a different filter syntax (likely a --query or folder flag). No emails were retrieved; the command needs corrected flags.

## Facts
- Command ran himalaya envelope list --account default --page-size 40 unread and himalaya envelope list --account gmail --page-size 40 unread
- Himalaya CLI rejected 'unread' as an unexpected positional argument for both accounts
- Exit code was 0 because errors were piped through tail and echo

## Concepts
- himalaya CLI
- email filtering
- CLI argument syntax

_Importance: 3 · Confidence: 1_
