---
type: FileRead
title: Read personal_assistant/commands.py
description: Inspecting command handlers for the personal assistant plugin
resource: agentmemory://observation/obs_mxok593l_ccf1885b9bef
tags: ["command pattern", "state management", "plugin architecture", "chief-of-staff mode", "fileread"]
timestamp: 2026-12-15T10:27:32.817990+00:00
source: agentmemory
session_id: local-36e6f2236effc2b8b3bb0ea0a53effb99369b0b5bc0d08faff2e84144ae6693f
importance: 3
confidence: 1
---
# Summary

Read the command implementation for the personal assistant plugin to understand how users interact with the assistant and its "Chief of Staff" mode. This provides insight into the command syntax and the underlying state management via the Ledger.

## Facts
- The file defines `make_pa_command`, which manages `/pa` commands.
- Supported commands include `/pa mode`, `/pa mode chief-of-staff [on|off]`, and `/pa status`.
- The `chief-of-staff` mode interacts with `automation_workflow` to start/stop jobs and rules.
- Status tracking uses a `Ledger` object and `setup.state` to track progress across sections like 'profile' and 'chief_of_staff'.

## Concepts
- command pattern
- state management
- plugin architecture
- chief-of-staff mode

## Files
- `/Users/davec/.hermes/profiles/free/plugins/personal-assistant/personal_assistant/commands.py`

_Importance: 3 · Confidence: 1_
