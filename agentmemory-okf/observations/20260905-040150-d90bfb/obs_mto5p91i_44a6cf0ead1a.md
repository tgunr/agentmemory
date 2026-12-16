---
type: FileRead
title: Read prompt_builder.py system prompts
description: Exploring platform-specific system instructions for the agent
resource: agentmemory://observation/obs_mto5p91i_44a6cf0ead1a
tags: ["system prompting", "platform-specific formatting", "media attachment protocols", "markdown rendering", "fileread"]
timestamp: 2026-09-05T09:04:22.273847+00:00
source: agentmemory
session_id: 20260905_040150_d90bfb
importance: 3
confidence: 1
---
# Summary

The user read a portion of prompt_builder.py to understand how the agent adapts its behavior and formatting rules across different interface platforms like Slack, CLI, and Desktop.

## Facts
- The agent uses different system prompts based on the communication channel (slack, signal, email, cron, cli, tui, desktop).
- Slack and Signal support specific markdown and media formatting (MEDIA:/path).
- CLI and TUI modes do not intercept MEDIA: tags and require plain text paths.
- Cron mode is autonomous as there is no user present for clarification.
- Desktop mode supports full GitHub-flavored markdown including tables and math.

## Concepts
- system prompting
- platform-specific formatting
- media attachment protocols
- markdown rendering

## Files
- `/Users/davec/.hermes/hermes-agent/agent/prompt_builder.py`

_Importance: 3 · Confidence: 1_
