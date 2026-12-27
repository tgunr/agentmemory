---
type: Error
title: himalaya mailbox list fails due to missing -w argument value
description: SSH command to mini.local via cron task exited with code 2
resource: agentmemory://observation/obs_my030cho_1dbc494237a9
tags: ["himalaya CLI", "SSH remote execution", "command-line argument validation", "--max-width flag", "error"]
timestamp: 2026-12-23T12:01:04.572421+00:00
source: agentmemory
session_id: local-edeb36a47b1e002cc900041a1d95a01252a25fed5fe99560370756bd4cc98dae
importance: 4
confidence: 1
---
# Summary

A terminal command run over SSH to mini.local attempted to list himalaya mailboxes with the -w flag, but himalaya requires a value for --max-width <COLUMNS>. The command failed with exit code 2 after 830 ms, indicating a CLI argument validation error rather than a connection or authentication issue.

## Facts
- Command: timeout 90 ssh -o BatchMode=yes mini.local 'himalaya mailbox list --account default -w 2>&1'
- Exit code: 2; duration: 830 ms
- stderr: error: a value is required for '--max-width <COLUMNS>' but none was supplied
- Task ID: cron:3ab5b1d9245e:4603b3aff5e742cb8fa191b00372567e; tool call ID: call_e3615422441b444e646b74ed

## Concepts
- himalaya CLI
- SSH remote execution
- command-line argument validation
- --max-width flag

_Importance: 4 · Confidence: 1_
