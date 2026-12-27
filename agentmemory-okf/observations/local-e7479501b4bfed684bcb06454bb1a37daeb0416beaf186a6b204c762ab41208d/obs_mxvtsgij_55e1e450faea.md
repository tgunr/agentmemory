---
type: CommandRun
title: himalaya folder list command not recognized
description: Terminal command failed with unrecognized subcommand error
resource: agentmemory://observation/obs_mxvtsgij_55e1e450faea
tags: ["CLI command error", "himalaya email client", "unrecognized subcommand", "commandrun"]
timestamp: 2026-12-20T12:31:55.289698+00:00
source: agentmemory
session_id: local-e7479501b4bfed684bcb06454bb1a37daeb0416beaf186a6b204c762ab41208d
importance: 4
confidence: 1
---
# Summary

A terminal command was run to list folders in the himalaya email client using the default account. The command failed because himalaya does not recognize 'folder' as a subcommand, indicating either incorrect syntax or that folder management uses a different command structure. Despite the error output, the process exited with code 0.

## Facts
- Executed: /opt/homebrew/bin/himalaya folder list --account default
- Error: unrecognized subcommand 'folder'
- Exit code was 0 despite the error message
- himalaya binary is located at /opt/homebrew/bin/himalaya

## Concepts
- CLI command error
- himalaya email client
- unrecognized subcommand

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
