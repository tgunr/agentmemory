---
type: CommandRun
title: OpenCode session storage and snapshot inspection
description: Terminal diagnostic of local OpenCode session metadata, snapshots, and repos
resource: agentmemory://observation/obs_muxu7n8i_3ba18a474a57
tags: ["OpenCode session storage", "message count inspection", "snapshot repository directories", "security scan approval", "commandrun"]
timestamp: 2026-10-07T08:20:09.183456+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 3
confidence: 1
---
# Summary

The terminal command enumerated OpenCode message storage sessions and listed snapshot and repos directories. It found three sessions with 24, 2, and 14 messages, all newest at 2026-06-15 04:37, plus two snapshot directories and an empty repos directory. The command completed successfully but triggered a high-severity security scan that was auto-approved by smart approval.

## Facts
- Command iterated ~/.local/share/opencode/storage/message/ses_* to count message files and newest modification time per session.
- Session ses_6caa83f01ffeYpv8Yi2N9xx5Mp had 24 messages and newest timestamp 2026-06-15 04:37.
- Session ses_6ffd822d0ffeCfsWk7C2eGoxro had 2 messages and newest timestamp 2026-06-15 04:37.
- Session ses_6ffd85504ffe6iRP4aap8gJ8CV had 14 messages and newest timestamp 2026-06-15 04:37.
- ~/.local/share/opencode/snapshot contained directories 86cf30312a0e9feabcd6d4a2d8665a855549f80b dated Jul 22 08:53 and 483a92d62dbb9e435baffa47430171d1e74c0a8f dated Jul 20 12:29.
- ~/.local/share/opencode/repos was empty with total 0.
- Command exited 0 but was flagged HIGH by a security scan for an unresolved nested executable body and incomplete nested command analysis, then auto-approved by smart approval.

## Concepts
- OpenCode session storage
- message count inspection
- snapshot repository directories
- security scan approval

## Files
- `~/.local/share/opencode/storage/message`
- `~/.local/share/opencode/snapshot`
- `~/.local/share/opencode/snapshot/86cf30312a0e9feabcd6d4a2d8665a855549f80b`
- `~/.local/share/opencode/snapshot/483a92d62dbb9e435baffa47430171d1e74c0a8f`
- `~/.local/share/opencode/repos`

_Importance: 3 · Confidence: 1_
