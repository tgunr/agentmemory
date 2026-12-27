---
type: CommandRun
title: Himalaya Gmail envelope search via terminal
description: Searched Gmail account for emails after 2026-12-22 using himalaya CLI
resource: agentmemory://observation/obs_my19unz9_4af34afa15b1
tags: ["Himalaya email CLI", "Gmail envelope search", "terminal command execution", "commandrun"]
timestamp: 2026-12-24T08:00:23.013504+00:00
source: agentmemory
session_id: local-6d28e84bd29dc6163745b4d7600ae799f9b27eaee47ae21b1c7bcac7cc2e0b54
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search Gmail envelopes for messages after 2026-12-22, returning up to 60 results. The command completed successfully in 949 ms with no errors, listing message IDs, subjects, senders, dates, and sizes. Output was truncated in the observation, showing recent correspondence from newsletters and personal contacts.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail -s 60 "after 2026-12-22" 2>&1 | tail -60
- Tool: terminal, duration: 949 ms, status: ok, error_message: null
- Task ID: cron:4146a8cc1cca:ae3b1a45b65743eca4df081f8ffd7ade
- Results include emails from Quora Digest, davec@mac.com, fduncanh, Ground News, Grok Bot, Kilo dated 2026-12-23 to 2026-12-24
- Output was truncated after showing message IDs 114977 down to 114965

## Concepts
- Himalaya email CLI
- Gmail envelope search
- terminal command execution

_Importance: 3 · Confidence: 1_
