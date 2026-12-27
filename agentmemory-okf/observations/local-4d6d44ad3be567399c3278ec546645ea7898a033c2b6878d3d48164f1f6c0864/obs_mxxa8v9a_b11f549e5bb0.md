---
type: CommandRun
title: Himalaya Gmail envelope search after 2026-12-20
description: Terminal command listing recent emails via himalaya
resource: agentmemory://observation/obs_mxxa8v9a_b11f549e5bb0
tags: ["email search", "himalaya", "Gmail envelope search", "commandrun"]
timestamp: 2026-12-21T13:00:20.926181+00:00
source: agentmemory
session_id: local-4d6d44ad3be567399c3278ec546645ea7898a033c2b6878d3d48164f1f6c0864
importance: 3
confidence: 1
---
# Summary

A terminal command used himalaya to search Gmail envelopes for messages after 2026-12-20, successfully returning a table of 10 emails from senders such as Quora Digest, Ollama, Internxt, Tailscale, and davec@mac.com. The search completed with exit code 0 and no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail -- 'after 2026-12-20' 2&>1 | head -50
- Exit code 0, no error, duration 704 ms
- 10 emails returned including subjects from Ollama, Internxt, Quora Digest, Tailscale, and davec@mac.com
- Task ID: cron:4146a8cc1cca:22f179ab8a954ca0a97838a1e06148ad

## Concepts
- email search
- himalaya
- Gmail envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
