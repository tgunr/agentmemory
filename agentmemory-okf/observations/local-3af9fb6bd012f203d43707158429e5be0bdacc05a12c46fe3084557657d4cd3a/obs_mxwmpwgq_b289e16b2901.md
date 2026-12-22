---
type: CommandRun
title: himalaya envelope list fails with invalid --folder flag
description: Terminal command attempted to list iCloud and Gmail Junk folders using himalaya CLI
resource: agentmemory://observation/obs_mxwmpwgq_b289e16b2901
tags: ["himalaya CLI", "email envelope listing", "command line argument validation", "iCloud", "Gmail", "commandrun"]
timestamp: 2026-12-21T02:01:44.858771+00:00
source: agentmemory
session_id: local-3af9fb6bd012f203d43707158429e5be0bdacc05a12c46fe3084557657d4cd3a
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to enumerate junk email folders for iCloud and Gmail accounts using the himalaya CLI. The command incorrectly passed --folder Junk, which is not a supported flag for himalaya envelope list (only --account is accepted). Both invocations failed with an argument error, indicating the folder-filtering approach needs revision.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --folder Junk --page-size 12 for iCloud
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --folder Junk --page-size 12 for Gmail
- Both commands returned error: unexpected argument '--folder' found
- himalaya envelope list usage: himalaya envelope list --account <NAME> only
- Exit code was 0 despite himalaya errors; tool_output captured stderr text
- Task ID: cron:4146a8cc1cca:d9df6dd7dcb64e35acd7497356721119

## Concepts
- himalaya CLI
- email envelope listing
- command line argument validation
- iCloud
- Gmail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
