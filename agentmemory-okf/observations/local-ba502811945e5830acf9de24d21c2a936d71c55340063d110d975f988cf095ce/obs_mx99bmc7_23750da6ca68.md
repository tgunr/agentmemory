---
type: discovery
title: Describe process_manage tool capabilities
description: tool_describe returned the full parameter schema for process_manage
resource: agentmemory://observation/obs_mx99bmc7_23750da6ca68
tags: ["process_manage", "background process management", "terminal process control", "discovery"]
timestamp: 2026-12-04T17:28:01.495527+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 2
confidence: 1
---
# Summary

A tool_describe call was made to inspect the process_manage tool. The response returned its complete JSON schema, revealing that it manages terminal background processes with actions for polling, waiting, logging, killing, writing stdin, submitting input with newline, closing stdin, and handoffing between subagents. No error occurred; the call completed in 933ms.

## Facts
- Tool name: process_manage
- Actions supported: list, poll, log, wait, kill, write, submit, close, handoff
- session_id required for all actions except list; accepts unique prefix match
- write sends raw stdin bytes without newline; submit appends Enter for prompts
- close sends EOF to stdin; kill terminates the process
- handoff transfers a running subagent-owned process to the parent agent with a one-sentence purpose
- Completed results retrievable by session_id for up to 7 days; newest 64 results per profile with rolling output tail

## Concepts
- process_manage
- background process management
- terminal process control

_Importance: 2 · Confidence: 1_
