---
type: Error
title: Command Failure: himalaya envelope list
description: Terminal command error due to invalid argument
resource: agentmemory://observation/obs_mxot6jd6_7e8d526d02cc
tags: ["CLI argument error", "himalaya CLI", "command line syntax", "error"]
timestamp: 2026-12-15T14:40:29.322285+00:00
source: agentmemory
session_id: local-4809ca9e5d3e2a7df49e6050e07d7f5c03882a417068cba356a3d2997e646e13
importance: 3
confidence: 1
---
# Summary

An attempt to list Gmail envelopes using the 'himalaya' CLI failed because the 'after' argument is not supported by the 'envelope list' command. The tool output suggests checking '--help' for correct usage.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail after 2026-12-14
- Error: unexpected argument 'after' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI
- command line syntax

_Importance: 3 · Confidence: 1_
