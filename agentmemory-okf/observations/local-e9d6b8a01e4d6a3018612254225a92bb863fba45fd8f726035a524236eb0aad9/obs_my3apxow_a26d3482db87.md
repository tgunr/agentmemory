---
type: CommandRun
title: Himalaya folder list fails with unrecognized subcommand
description: Ran against default and gmail accounts via terminal
resource: agentmemory://observation/obs_my3apxow_a26d3482db87
tags: ["himalaya email CLI", "folder list subcommand", "command not found", "commandrun"]
timestamp: 2026-12-25T18:00:14.288905+00:00
source: agentmemory
session_id: local-e9d6b8a01e4d6a3018612254225a92bb863fba45fd8f726035a524236eb0aad9
importance: 4
confidence: 1
---
# Summary

Attempted to list email folders using himalaya for both default and gmail accounts. The command failed because 'folder' is not a recognized subcommand of himalaya, indicating a different CLI verb is needed or folder listing is unsupported in this version.

## Facts
- Command: /opt/homebrew/bin/himalaya folder list --account default 2>&1 | head -30; echo ---; /opt/homebrew/bin/himalaya folder list --account gmail 2>&1 | head -30
- Both accounts returned: error: unrecognized subcommand 'folder'
- Exit code was 0 despite error output; status ok, is_error false
- himalaya binary located at /opt/homebrew/bin/himalaya

## Concepts
- himalaya email CLI
- folder list subcommand
- command not found

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
