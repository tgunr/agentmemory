---
type: discovery
title: tool_describe inspected process_manage capabilities
description: post_tool_call hook output from cron task
resource: agentmemory://observation/obs_mxx2b3h2_767dfdffc993
tags: ["process management", "background terminal processes", "process_manage tool", "tool_describe", "discovery"]
timestamp: 2026-12-21T09:18:07.958050+00:00
source: agentmemory
session_id: local-e2f2dd67ee979a42b96410cf0d71b0360a9f0ef5d0460aec24a1423a3981cbf1
importance: 3
confidence: 1
---
# Summary

The agent called tool_describe with names=["process_manage"] to inspect the process management tool. The tool supports poll, log, wait, kill, write, submit, close, and handoff actions for controlling background terminal processes. Completed results remain retrievable by session_id for up to 7 days, with a rolling tail of the newest 64 results per profile.

## Facts
- tool_describe was called with names=["process_manage"]
- process_manage supports actions: list, poll, log, wait, kill, write, submit, close, handoff
- Completed results retrievable by session_id for up to 7 days, newest 64 results per profile
- submit appends Enter; write sends raw bytes without newline
- handoff transfers running process to parent agent with a one-sentence purpose
- Subagent-owned processes are killed when subagent finishes; notifications never reach parent
- Call succeeded with status ok, duration 90ms

## Concepts
- process management
- background terminal processes
- process_manage tool
- tool_describe

_Importance: 3 · Confidence: 1_
