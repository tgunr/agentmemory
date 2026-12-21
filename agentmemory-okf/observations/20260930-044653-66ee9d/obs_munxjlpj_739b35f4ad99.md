---
type: FileRead
title: Read slash_commands_branch_thread.py showing /branch sibling thread logic
description: Retrieved first 120 lines of the gateway slash command branch thread module
resource: agentmemory://observation/obs_munxjlpj_739b35f4ad99
tags: ["slash command handler", "sibling thread creation", "platform adapter", "SessionSource", "fileread"]
timestamp: 2026-09-30T09:55:44.164924+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 5
confidence: 1
---
# Summary

Read the branch thread helper module that defines platform sets, flag parsing, parent resolution, and destination source construction for the /branch slash command. The module keeps thread-capable platforms separate from in-place behavior and delegates the handler to slash_commands_session.py.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/gateway/slash_commands_branch_thread.py
- /branch opens a NEW sibling thread on Discord, Telegram, Slack, and Matrix, leaving the current chat bound to the original session
- /branch --here keeps legacy in-place switching; platforms without threads and the CLI always branch in place
- BRANCH_THREAD_PLATFORMS = frozenset({Platform.DISCORD, Platform.TELEGRAM, Platform.SLACK, Platform.MATRIX})
- BRANCH_HERE_FLAG = "--here"
- Functions identified: parse_branch_args, branch_thread_parent, branch_dest_source, format_thread_ (truncated)
- The actual handler lives in slash_commands_session.py; this module contains pure helpers only
- Discord DMs and threads with unknown parent channel return None from branch_thread_parent

## Concepts
- slash command handler
- sibling thread creation
- platform adapter
- SessionSource

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/slash_commands_branch_thread.py`

_Importance: 5 · Confidence: 1_
