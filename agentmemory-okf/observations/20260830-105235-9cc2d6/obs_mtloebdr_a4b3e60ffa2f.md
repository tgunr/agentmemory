---
type: discovery
title: Investigated hermes CLI messaging and gateway.sock protocol
description: Checked gateway.sock access, chat subcommand options, and send target formats
resource: agentmemory://observation/obs_mtloebdr_a4b3e60ffa2f
tags: ["hermes CLI", "gateway.sock protocol", "message delivery targets", "session management", "discovery"]
timestamp: 2026-09-03T15:24:26.268301+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Explored the hermes CLI to understand how to send messages and interact with sessions. The gateway.sock does not accept raw echo/cat operations, suggesting a structured protocol. The chat and send subcommands provide session management and multi-platform message delivery capabilities.

## Facts
- Writing "PING" directly to /Users/davec/.hermes/gateway.sock failed with "Operation not supported on socket"
- hermes chat supports --resume SESSION_ID, --continue [SESSION_NAME], --oneshot, -q QUERY, --query-file PATH, --worktree, --max-turns, and --run-budget options
- hermes send uses --to TARGET with formats: 'platform', 'platform:chat_id', 'platform:chat_id:thread_id', or 'platform:#channel-name'
- hermes send supports --file PATH (stdin with '-'), --list (optional platform filter), --quiet, and --json flags
- hermes send targets include telegram, discord, slack, signal platforms

## Concepts
- hermes CLI
- gateway.sock protocol
- message delivery targets
- session management

## Files
- `/Users/davec/.hermes/gateway.sock`

_Importance: 4 · Confidence: 1_
