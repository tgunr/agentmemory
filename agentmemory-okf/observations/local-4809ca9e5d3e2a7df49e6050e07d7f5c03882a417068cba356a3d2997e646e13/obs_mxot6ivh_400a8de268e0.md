---
type: Error
title: Terminal Command Error: himalaya envelope list
description: Failed attempt to list envelopes with an invalid 'after' argument
resource: agentmemory://observation/obs_mxot6ivh_400a8de268e0
tags: ["CLI argument error", "himalaya CLI", "command syntax", "error"]
timestamp: 2026-12-15T14:40:28.685944+00:00
source: agentmemory
session_id: local-4809ca9e5d3e2a7df49e6050e07d7f5c03882a417068cba356a3d2997e646e13
importance: 3
confidence: 1
---
# Summary

The attempt to filter himalaya envelopes using an 'after' argument failed because the 'after' keyword is not a valid argument for the 'envelope list' command. The CLI expects standard options and does not recognize this positional or flag-based filter.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default after 2026-12-14
- Error: unexpected argument 'after' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI
- command syntax

_Importance: 3 · Confidence: 1_
