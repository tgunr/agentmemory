---
type: CommandRun
title: Himalaya CLI folder subcommand not recognized
description: Terminal command to list email folders failed for both default and gmail accounts
resource: agentmemory://observation/obs_mxvqjhk4_e52ec9c18ac7
tags: ["himalaya CLI email client", "command-line interface subcommands", "commandrun"]
timestamp: 2026-12-20T11:00:57.891017+00:00
source: agentmemory
session_id: local-775f53d10e81d350397dd8eca902d6a5e612045a11e7d5d8235578b1faca3020
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email folders using the himalaya CLI for both default and gmail accounts, but the folder subcommand is not recognized by the installed version, indicating either a different CLI structure, version mismatch, or missing subcommand support.

## Facts
- Executed: himalaya folder list --account default and himalaya folder list --account gmail via /opt/homebrew/bin/himalaya
- Error: unrecognized subcommand 'folder' returned for both accounts
- Exit code: 0 despite himalaya reporting usage error
- himalaya binary path: /opt/homebrew/bin/himalaya

## Concepts
- himalaya CLI email client
- command-line interface subcommands

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
