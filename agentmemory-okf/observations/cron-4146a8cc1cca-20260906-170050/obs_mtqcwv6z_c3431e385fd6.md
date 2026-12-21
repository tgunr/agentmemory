---
type: CommandRun
title: Himalaya message show failed: unrecognized subcommand
description: Attempted to read Himalaya message 112080 on the default account
resource: agentmemory://observation/obs_mtqcwv6z_c3431e385fd6
tags: ["Himalaya CLI", "message subcommand", "CLI usage error", "--help", "commandrun"]
timestamp: 2026-09-06T22:01:47.222551+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_170050
importance: 2
confidence: 1
---
# Summary

A terminal attempt to display Himalaya message 112080 for the default account failed because the installed CLI does not recognize 'show' as a message subcommand. The output suggested checking --help for valid usage.

## Facts
- Command: himalaya message show --account default 112080
- Error: error: unrecognized subcommand 'show'
- Himalaya printed usage: himalaya message [OPTIONS] <COMMAND>
- The command exited with code 0 despite reporting the error

## Concepts
- Himalaya CLI
- message subcommand
- CLI usage error
- --help

_Importance: 2 · Confidence: 1_
