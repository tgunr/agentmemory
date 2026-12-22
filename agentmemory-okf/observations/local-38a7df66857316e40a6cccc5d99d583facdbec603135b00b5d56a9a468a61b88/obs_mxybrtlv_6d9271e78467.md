---
type: CommandRun
title: Himalaya CLI envelope list help and invalid folder subcommand
description: Ran himalaya envelope list --help and himalaya folder --help
resource: agentmemory://observation/obs_mxybrtlv_6d9271e78467
tags: ["CLI email client", "himalaya", "command-line help", "commandrun"]
timestamp: 2026-12-22T06:30:51.043875+00:00
source: agentmemory
session_id: local-38a7df66857316e40a6cccc5d99d583facdbec603135b00b5d56a9a468a61b88
importance: 3
confidence: 1
---
# Summary

Ran help commands for the himalaya email CLI to inspect the `envelope list` subcommand options and check for a `folder` subcommand. The envelope list help displayed successfully with pagination and rendering options, while `himalaya folder` returned an unrecognized subcommand error.

## Facts
- himalaya is a CLI email client installed at /opt/homebrew/bin/himalaya
- `himalaya envelope list` lists envelopes for the active account, ordered by date descending
- Options include --mailbox/-m, --page/-p (default 1), --page-size/-s (default 25), --max-width/-w, --recipient/-r, --has-attachment, --config/-c
- `himalaya folder` is not a recognized subcommand; error: unrecognized subcommand 'folder'
- Command exited with code 0 despite the folder subcommand error

## Concepts
- CLI email client
- himalaya
- command-line help

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
