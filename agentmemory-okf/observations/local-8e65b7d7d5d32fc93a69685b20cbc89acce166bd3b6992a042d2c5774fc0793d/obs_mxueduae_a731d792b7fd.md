---
type: Error
title: Terminal command blocked by security policy in single-query mode
description: Hermes turn attempted dangerous osascript command without user approval
resource: agentmemory://observation/obs_mxueduae_a731d792b7fd
tags: ["terminal command blocking", "single-query mode", "Hermes turn", "osascript security restriction", "config.yaml approvals", "error"]
timestamp: 2026-12-19T12:32:52.886268+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 5
confidence: 1
---
# Summary

A terminal command targeting pro.local via SSH was blocked by the security system because it involved osascript from an untrusted source. The block occurred during a Hermes single-query turn where no user was present to approve the dangerous command. The suggested remediation is to modify config.yaml to approve single-query mode or find an alternative approach avoiding osascript.

## Facts
- Command blocked because osascript program comes from a script file, pipe, carrier or expansion and cannot be reviewed
- Single-query run (-q) was started by a Hermes turn, not by a user present to approve it
- To allow dangerous commands in single-query mode, set approvals.single_query_mode: approve in config.yaml
- Task ID: 7df0dabc-304a-4671-8af9-f55040d946ca, Tool call ID: call_5cf8d17509af70048224e6cf
- Command duration: 49ms, exit code: -1, status: blocked
- Command targeted pro.local via SSH to check PopClip app, extensions, cliclick, osascript, macOS version, node, and python3

## Concepts
- terminal command blocking
- single-query mode
- Hermes turn
- osascript security restriction
- config.yaml approvals

## Files
- `config.yaml`

_Importance: 5 · Confidence: 1_
