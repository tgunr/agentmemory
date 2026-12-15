---
type: discovery
title: Review macOS Reminders integration guide
description: Accessing technical documentation for remindctl
resource: agentmemory://observation/obs_mx3eaov5_12d42a0e4378
tags: ["macOS integration", "remindctl", "Apple Reminders", "CLI automation", "discovery"]
timestamp: 2026-11-30T15:00:39.137773+00:00
source: agentmemory
session_id: local-a204863e4102f73f25bbfdeed3a73e667a3cee37c2e83ac80758e29be0bcb067
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the macOS Reminders integration. This defines the specific CLI commands and usage patterns for managing Apple Reminders via the `remindctl` tool.

## Facts
- Uses `remindctl` CLI tool installed via Homebrew (`steipete/tap/remindctl`)
- Distinguishes between `--due` (due date) and `--alarm` (notification trigger) flags
- Supports JSON output via `--json` for programmatic verification
- Supports natural language dates like `today`, `tomorrow`, and ISO 8601

## Concepts
- macOS integration
- remindctl
- Apple Reminders
- CLI automation

## Files
- `references/apple-reminders.md`

_Importance: 5 · Confidence: 1_
