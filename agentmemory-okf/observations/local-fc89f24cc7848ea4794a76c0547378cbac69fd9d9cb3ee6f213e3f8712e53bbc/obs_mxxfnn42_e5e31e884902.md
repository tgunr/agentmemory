---
type: CommandRun
title: Himalaya folder list failed with unrecognized subcommand
description: Terminal command attempted to list mail folders for default and gmail accounts
resource: agentmemory://observation/obs_mxxfnn42_e5e31e884902
tags: ["Himalaya CLI", "mail folder listing", "unrecognized subcommand", "terminal exit status", "shell piping", "commandrun"]
timestamp: 2026-12-21T15:31:48.290665+00:00
source: agentmemory
session_id: local-fc89f24cc7848ea4794a76c0547378cbac69fd9d9cb3ee6f213e3f8712e53bbc
importance: 2
confidence: 1
---
# Summary

The agent attempted to enumerate mail folders through the Himalaya CLI for two accounts. The CLI rejected the folder subcommand, so the intended folder listing did not succeed even though the overall command reported success.

## Facts
- Ran /opt/homebrew/bin/himalaya folder list --account default and /opt/homebrew/bin/himalaya folder list --account gmail from /tmp
- Both commands returned error: unrecognized subcommand 'folder' with usage himalaya [OPTIONS] [COMMAND]
- Tool status was ok and exit_code was 0, but the visible output contained the error, likely because the command was piped to head

## Concepts
- Himalaya CLI
- mail folder listing
- unrecognized subcommand
- terminal exit status
- shell piping

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
