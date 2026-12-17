---
type: Error
title: Command failure: himalaya envelope list
description: Terminal command failed due to invalid syntax
resource: agentmemory://observation/obs_mwz1u9q0_5bf7e22cf00d
tags: ["CLI argument error", "himalaya CLI", "envelope management", "error"]
timestamp: 2026-11-27T14:00:52.920387+00:00
source: agentmemory
session_id: local-804da977aa83d82cb2cac8074a642fe4b4229c693e6e296375202c62adaa4088
importance: 3
confidence: 1
---
# Summary

An attempt to list envelopes using the himalaya CLI failed because the 'after' argument is not supported by the 'envelope list' subcommand. The user needs to check the CLI documentation or use the correct flag for date filtering.

## Facts
- Command attempted: himalaya envelope list --account default --page-size 50 after 2026-11-25
- Error message: unexpected argument 'after' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI
- envelope management

_Importance: 3 · Confidence: 1_
