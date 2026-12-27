---
type: Error
title: Himalaya CLI: 'folder' subcommand not recognized
description: Attempted to list folders for default and gmail accounts
resource: agentmemory://observation/obs_my0k747t_a3bd362dd5b6
tags: ["Himalaya CLI", "email folder listing", "CLI version mismatch", "error"]
timestamp: 2026-12-23T20:02:13.913907+00:00
source: agentmemory
session_id: local-6d50f76be3b88373212cf80d20656d9aff9321b3296fde8251908d5fc32967fa
importance: 4
confidence: 1
---
# Summary

The agent tried listing mail folders for the default and gmail accounts using himalaya folder list, but the installed himalaya CLI does not recognize 'folder' as a subcommand. The correct command syntax must be discovered via himalaya --help or documentation.

## Facts
- Command ran: himalaya folder list --account default and --account gmail
- Both returned "error: unrecognized subcommand 'folder'"
- Process exit code was 0 despite error output
- Installed himalaya version lacks the 'folder' subcommand

## Concepts
- Himalaya CLI
- email folder listing
- CLI version mismatch

_Importance: 4 · Confidence: 1_
