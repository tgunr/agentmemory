---
type: CommandRun
title: himalaya envelope list rejects --folder flag
description: Terminal command to list Junk envelopes for gmail and default accounts failed
resource: agentmemory://observation/obs_mxxbc1j3_38f9b4a1b4b6
tags: ["himalaya CLI", "command-line argument validation", "email envelope listing", "commandrun"]
timestamp: 2026-12-21T13:30:48.639065+00:00
source: agentmemory
session_id: local-ba9bf5291be881abaeae030090b56f713a46ceee0ccc58a5501e9ed26b5812af
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes in the Junk folder for two accounts using the himalaya CLI. The envelope list subcommand does not accept a --folder flag, only --account, so both invocations failed with an unexpected argument error. This shows folder filtering is unsupported or requires a different subcommand in himalaya.

## Facts
- Command invoked himalaya envelope list with --account, --folder Junk, and --page-size 15 for gmail and default accounts
- Error output: unexpected argument '--folder' found
- CLI usage shown: himalaya envelope list --account NAME
- Both account invocations produced identical argument errors
- Terminal exit code was 0 despite subcommand failures

## Concepts
- himalaya CLI
- command-line argument validation
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
