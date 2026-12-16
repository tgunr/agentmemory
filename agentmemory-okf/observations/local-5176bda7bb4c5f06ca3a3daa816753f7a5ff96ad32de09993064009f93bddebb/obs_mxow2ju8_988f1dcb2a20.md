---
type: Error
title: Terminal Command Failure: himalaya envelope
description: Attempted to use unrecognized 'read' subcommand
resource: agentmemory://observation/obs_mxow2ju8_988f1dcb2a20
tags: ["CLI subcommand error", "himalaya CLI", "error"]
timestamp: 2026-12-15T16:01:22.160079+00:00
source: agentmemory
session_id: local-5176bda7bb4c5f06ca3a3daa816753f7a5ff96ad32de09993064009f93bddebb
importance: 3
confidence: 1
---
# Summary

An attempt to read a himalaya envelope failed because the 'read' subcommand is not supported by the himalaya CLI. The user needs to consult the himalaya help documentation to find the correct subcommand for envelope operations.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope read --account gmail 114512
- Error: unrecognized subcommand 'read'
- Exit code: 2

## Concepts
- CLI subcommand error
- himalaya CLI

_Importance: 3 · Confidence: 1_
