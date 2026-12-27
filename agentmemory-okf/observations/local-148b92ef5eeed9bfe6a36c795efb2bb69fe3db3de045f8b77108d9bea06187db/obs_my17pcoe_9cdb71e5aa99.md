---
type: CommandRun
title: himalaya folder list failed: unrecognized subcommand
description: Attempted to list mail folders for default and gmail accounts via himalaya CLI
resource: agentmemory://observation/obs_my17pcoe_9cdb71e5aa99
tags: ["himalaya CLI", "mail folder listing", "CLI subcommand error", "commandrun"]
timestamp: 2026-12-24T07:00:15.854873+00:00
source: agentmemory
session_id: local-148b92ef5eeed9bfe6a36c795efb2bb69fe3db3de045f8b77108d9bea06187db
importance: 2
confidence: 1
---
# Summary

A cron task tried to enumerate mail folders using the himalaya CLI's folder list subcommand. The CLI rejected 'folder' as an unrecognized subcommand, so no mailbox data was returned. This may indicate a different himalaya version or subcommand syntax that needs checking with himalaya --help.

## Facts
- Ran /opt/homebrew/bin/himalaya folder list --account default and --account gmail
- Both invocations returned "error: unrecognized subcommand 'folder'" with himalaya usage output
- Tool reported status ok with exit_code 0, likely because output was piped through head
- No folder listing was obtained; the himalaya CLI version appears to lack or rename the folder subcommand

## Concepts
- himalaya CLI
- mail folder listing
- CLI subcommand error

_Importance: 2 · Confidence: 1_
