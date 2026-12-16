---
type: Error
title: Command failure: himalaya envelope search
description: Terminal command failed due to invalid query syntax
resource: agentmemory://observation/obs_mxox6j1h_bf1e5b0cf2a5
tags: ["CLI syntax error", "himalaya CLI", "command line argument parsing", "error"]
timestamp: 2026-12-15T16:32:27.365361+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 4
confidence: 1
---
# Summary

An attempt to search for emails using the 'himalaya' CLI tool failed because the tool's parser expects a search query string rather than accepting standard CLI flags like --date and --limit in the current position. This suggests a syntax error in how arguments are being passed to the envelope search command.

## Facts
- Command attempted: /opt/homebrew/bin/himalaya envelope search --account default --date 2026-12-15 --limit 50
- Error message indicates the search query parser failed at the '--date' flag
- Expected query tokens include: not, date, after, from, to, subject, body, flag, or nested filter
- The parser interpreted the flags themselves as the search query string

## Concepts
- CLI syntax error
- himalaya CLI
- command line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
