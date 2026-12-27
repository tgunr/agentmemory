---
type: CommandRun
title: Himalaya folder list command failed: unrecognized subcommand
description: Cron task attempting to list email folders via himalaya CLI
resource: agentmemory://observation/obs_my0qka1z_1c40e8782af9
tags: ["himalaya CLI", "email folder listing", "CLI subcommand compatibility", "commandrun"]
timestamp: 2026-12-23T23:00:25.703596+00:00
source: agentmemory
session_id: local-f9017372f373708e5767e03d8ff062c6f9f9c245f3fa25a2de2633c1188b58ab
importance: 4
confidence: 1
---
# Summary

The cron task attempted to list email folders using the himalaya CLI, but the installed version does not support the 'folder' subcommand. The correct subcommand for the installed himalaya version needs to be determined via --help.

## Facts
- Command: /opt/homebrew/bin/himalaya folder list --account default
- Error: unrecognized subcommand 'folder'
- Exit code reported 0 despite error output
- Himalaya CLI version's available commands differ from expected 'folder' subcommand

## Concepts
- himalaya CLI
- email folder listing
- CLI subcommand compatibility

_Importance: 4 · Confidence: 1_
