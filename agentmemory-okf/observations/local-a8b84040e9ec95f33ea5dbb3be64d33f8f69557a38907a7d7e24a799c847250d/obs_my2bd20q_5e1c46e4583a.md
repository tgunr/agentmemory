---
type: CommandRun
title: Himalaya email CLI commands failed with invalid subcommand and query syntax
description: Terminal command execution for Gmail mailbox listing and unread email search
resource: agentmemory://observation/obs_my2bd20q_5e1c46e4583a
tags: ["email CLI", "himalaya", "command line syntax error", "subcommand not found", "commandrun"]
timestamp: 2026-12-25T01:30:26.810790+00:00
source: agentmemory
session_id: local-a8b84040e9ec95f33ea5dbb3be64d33f8f69557a38907a7d7e24a799c847250d
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to list Gmail folders and search unread INBOX emails using the himalaya email CLI, but both operations failed. The installed himalaya version does not recognize the `folder` subcommand, and the search query `not flag seen -s 15` has a syntax error because `-s 15` is not separated by a space from the filter terms. Despite the errors, the shell command returned exit code 0.

## Facts
- Command executed: cd /tmp && echo "=== mailboxes gmail ==="; /opt/homebrew/bin/himalaya folder list --account gmail 2&>1 | head -30; echo "=== unread INBOX gmail ==="; /opt/homebrew/bin/himalaya envelope search --account gmail "not flag seen" -s 15 2&>1 | tail -22
- himalaya folder list failed: error: unrecognized subcommand 'folder'
- himalaya envelope search failed: cannot parse search emails query `not flag seen -s 15`, expected space between filters
- Command exit code was 0 despite both himalaya subcommands producing errors
- himalaya binary located at /opt/homebrew/bin/himalaya
- Task ID: cron:4146a8cc1cca:420240694a4047909587d92fb1bca5c7

## Concepts
- email CLI
- himalaya
- command line syntax error
- subcommand not found

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
