---
type: CommandRun
title: hermes pm CLI help exploration and invalid subcommand attempt
description: Ran from /Users/davec
resource: agentmemory://observation/obs_mwjg3evx_2eee6cd77aa8
tags: ["CLI package manager", "hermes pm subcommands", "command-line argument parsing", "commandrun"]
timestamp: 2026-11-16T15:55:35.321853+00:00
source: agentmemory
session_id: local-bdeff4a0d071d5405a3452ad4cc18e46de7b4432361b37e2cc7e464d310f0085
importance: 2
confidence: 1
---
# Summary

The user inspected the hermes pm package manager CLI help, which lists ten valid subcommands. They then attempted 'hermes pm list', which failed because 'list' is not a recognized subcommand. This confirms the available PM operations and that list is not among them.

## Facts
- hermes pm supports subcommands: lock, install, env, doctor, repair, environment, gc, bundle, status, update
- 'hermes pm list' is invalid; error: argument cmd: invalid choice: 'list'
- Command exit code was 0

## Concepts
- CLI package manager
- hermes pm subcommands
- command-line argument parsing

## Files
- `/Users/davec`

_Importance: 2 · Confidence: 1_
