---
type: Error
title: himalaya folder subcommand not recognized
description: Attempted to list email folders for default and gmail accounts
resource: agentmemory://observation/obs_my3jb3rn_8df7ec883878
tags: ["himalaya CLI", "email client folder listing", "CLI subcommand discovery", "error"]
timestamp: 2026-12-25T22:00:38.867267+00:00
source: agentmemory
session_id: local-231caf26d57259cc567a5389afddb309356298a42ef6148c8b11962e6682ba46
importance: 3
confidence: 1
---
# Summary

Ran himalaya CLI to list mail folders for the default and gmail accounts, but the folder subcommand is not recognized by this build. Both invocations returned the same usage error, indicating folder listing via this subcommand is unsupported or requires a different command.

## Facts
- Command: /opt/homebrew/bin/himalaya folder list --account default and --account gmail
- Error: unrecognized subcommand 'folder' for both accounts
- himalaya printed usage info instead of folder listings
- Shell exit code was 0 due to pipe, though himalaya itself errored

## Concepts
- himalaya CLI
- email client folder listing
- CLI subcommand discovery

_Importance: 3 · Confidence: 1_
