---
type: CommandRun
title: Search email for Hugging Face security alerts
description: Using himalaya CLI to search envelopes
resource: agentmemory://observation/obs_mxop4loc_619cea46cab4
tags: ["email search", "security alert", "token expiration", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T12:47:00.540526+00:00
source: agentmemory
session_id: local-e46bedce477bbf6a37593543ed851b2850ace0d94fd6e12858f5564ae44213d5
importance: 5
confidence: 1
---
# Summary

The user searched for emails from Hugging Face using the himalaya CLI. The search returned two messages regarding an expired security token, indicating a need to rotate or update credentials.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default --json "from huggingface"
- Found two security alert emails from website+security@huggingface.co
- Subject: "[Hugging Face] Security alert: token expired"
- Email date: 2026-12-15T11:38:50Z

## Concepts
- email search
- security alert
- token expiration
- himalaya CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
