---
type: CommandRun
title: Himalaya email CLI command failures
description: Terminal command attempted Junk folder search and Gmail folder listing
resource: agentmemory://observation/obs_mxysy1o2_ad5759eed387
tags: ["Email CLI", "himalaya", "Command line argument parsing", "IMAP folder search", "commandrun"]
timestamp: 2026-12-22T14:31:34.898538+00:00
source: agentmemory
session_id: local-a4b5499cbcd9bcac265afae8bf9243181981dfb08c28b8c8362285fe0c3e24f5
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to search the Junk folder using himalaya envelope search and list Gmail folders using himalaya folder list. Both operations failed: the search could not parse --folder as part of the query string, and folder is not a recognized himalaya subcommand. The shell exited with code 0 despite the errors, indicating the command pipeline completed but the CLI invocations were invalid.

## Facts
- Tool: terminal; ran /opt/homebrew/bin/himalaya envelope search --account default --page-size 30 --folder Junk "after 2026-12-20"
- First error: cannot parse search emails query `--folder Junk after 2026-12-20`; expected `not`, `date`, `after`, `from`, `to`, `subject`, `body`, `flag`, or nested filter
- Second command: /opt/homebrew/bin/himalaya folder list --account gmail failed with "unrecognized subcommand 'folder'"
- Shell exit code was 0 despite CLI errors; duration 967ms; status ok
- Task ID: cron:4146a8cc1cca:dd1dcbdd0f4044f1aa0f88c3fc8c2cfc

## Concepts
- Email CLI
- himalaya
- Command line argument parsing
- IMAP folder search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
