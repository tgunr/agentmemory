---
type: CommandRun
title: Resumed latest Hermes session to query its session ID
description: Session did not report an ID; agent claimed no direct visibility
resource: agentmemory://observation/obs_mtloq5io_5d5b7c1eb545
tags: ["Hermes CLI", "session resume", "oneshot query", "commandrun"]
timestamp: 2026-09-03T15:33:38.540931+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

A oneshot query was run against the latest resumed Hermes session to ask for its session ID. The CLI resumed session 20260903_102659_ff86f3, but the agent did not return the ID, stating it lacks direct visibility into session metadata. The session metadata itself is visible in the CLI output.

## Facts
- Command: hermes chat --resume latest --query "What session ID are you in? Reply with just the ID." --provider kilocode --model kilo-auto/frontier --oneshot
- Resumed session 20260903_102659_ff86f3, titled "Reply with pong"
- Agent response: "I don't have direct visibility into a session ID from within this conversation context."
- Session ended with 6 messages (3 user, 0 tool calls), duration 5s
- Exit code 0

## Concepts
- Hermes CLI
- session resume
- oneshot query

_Importance: 4 · Confidence: 1_
