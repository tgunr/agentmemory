---
type: Error
title: Himalaya CLI command failed
description: Attempted to use unrecognized 'view' subcommand
resource: agentmemory://observation/obs_mxp0dmjl_23a2f0fa0bb7
tags: ["CLI subcommand error", "himalaya envelope", "error"]
timestamp: 2026-12-15T18:01:57.345787+00:00
source: agentmemory
session_id: local-2760f0cd5ddac39db74f8ad383f91712a20bb31b48276d915bb33e3495deb8fe
importance: 3
confidence: 1
---
# Summary

The attempt to view an envelope using the himalaya CLI failed because 'view' is not a valid subcommand for 'envelope'. The user needs to check the available commands via 'himalaya envelope --help'.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope view --account gmail 114527
- Exit code: 2
- Error message: unrecognized subcommand 'view'

## Concepts
- CLI subcommand error
- himalaya envelope

_Importance: 3 · Confidence: 1_
