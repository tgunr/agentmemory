---
type: CommandRun
title: himalaya folder list fails with unrecognized subcommand
description: Attempted to list iCloud and gmail email folders via himalaya CLI
resource: agentmemory://observation/obs_my35d5t7_ea9336e2da16
tags: ["himalaya CLI email client", "command-line folder listing", "email account configuration", "commandrun"]
timestamp: 2026-12-25T15:30:20.203449+00:00
source: agentmemory
session_id: local-563be04292928b717cba6eac540852f7ca0523fbb849321a7b0f2e696dcd11be
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email folders using himalaya for both iCloud (default) and gmail accounts, but himalaya does not recognize the 'folder' subcommand and returned usage errors for both. The shell exit code remained 0 because the failure originated from himalaya itself rather than the shell. This indicates the installed himalaya version or configuration does not support folder listing via that subcommand.

## Facts
- Command ran /opt/homebrew/bin/himalaya folder list for default (iCloud) and gmail accounts
- Both accounts returned "error: unrecognized subcommand 'folder'" followed by usage info
- Shell exit code was 0 despite himalaya subcommand errors
- Command duration was 254ms, status ok

## Concepts
- himalaya CLI email client
- command-line folder listing
- email account configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
