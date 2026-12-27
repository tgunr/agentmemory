---
type: CommandRun
title: himalaya folder subcommand not recognized
description: Attempted to list email folders for default and gmail accounts via terminal
resource: agentmemory://observation/obs_mxzufni2_215d757b0eb0
tags: ["himalaya email CLI", "command-line subcommand error", "email folder listing", "commandrun"]
timestamp: 2026-12-23T08:01:02.138608+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email folders using the himalaya CLI for both default and gmail accounts, but the 'folder' subcommand is not recognized by the installed version of himalaya. The tool printed usage information instead of folder listings. Despite the error, the process exited with code 0.

## Facts
- Command: /opt/homebrew/bin/himalaya folder list --account default and --account gmail
- Both accounts returned: error: unrecognized subcommand 'folder'
- Exit code was 0 despite the error message
- Command duration was 257ms
- Task ID: cron:4146a8cc1cca:1cee8bd5de8c4e3da1f43266c3c25744

## Concepts
- himalaya email CLI
- command-line subcommand error
- email folder listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
