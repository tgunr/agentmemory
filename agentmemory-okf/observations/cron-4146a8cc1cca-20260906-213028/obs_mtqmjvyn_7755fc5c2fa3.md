---
type: CommandRun
title: Help documentation for himalaya message read
description: Exploring himalaya CLI message reading options
resource: agentmemory://observation/obs_mtqmjvyn_7755fc5c2fa3
tags: ["CLI help documentation", "himalaya CLI", "message envelope", "command line arguments", "commandrun"]
timestamp: 2026-09-07T02:31:37.868045+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_213028
importance: 2
confidence: 1
---
# Summary

The user queried the help documentation for the himalaya CLI tool to understand how to read messages. This provides the necessary syntax and flags for interacting with message envelopes via the terminal.

## Facts
- Command used: himalaya message read --help
- The command reads human-friendly messages associated with envelope IDs
- Reading a message automatically applies the "seen" flag unless the --preview flag is used
- Supports --no-headers to read only the body
- Output formats available: plain (default) and json
- Configurable via HIMALAYA_CONFIG environment variable

## Concepts
- CLI help documentation
- himalaya CLI
- message envelope
- command line arguments

_Importance: 2 · Confidence: 1_
