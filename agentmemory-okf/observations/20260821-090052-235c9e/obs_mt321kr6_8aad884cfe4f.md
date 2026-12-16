---
type: FileRead
title: Read CLI dispatch documentation
description: Analyzing how /route and /model commands are handled in the system
resource: agentmemory://observation/obs_mt321kr6_8aad884cfe4f
tags: ["command dispatch", "slash commands", "shell expansion", "CLI vs Desktop UI parity", "fileread"]
timestamp: 2026-08-21T14:38:49.165896+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

The user read `cli-dispatch.md` to understand the command dispatch flow for slash commands. The documentation clarifies that `/route` relies on shell expansion and that the CLI and Desktop UIs handle the `/model` command differently.

## Facts
- The `/route` command is defined in `config.yaml` as a shell execution of `router.py` using `"$1"` for prompt arguments.
- Command dispatch for `/route` happens at the gateway/chat level, not within the CLI handler (`cli.py`).
- The CLI does not apply the model automatically via `/route`; it is advisory and requires a subsequent `/model` command.
- In the TUI/CLI, `/model <provider>/<model>` works directly, but in the desktop UI, `/model` opens a picker overlay instead of accepting arguments.

## Concepts
- command dispatch
- slash commands
- shell expansion
- CLI vs Desktop UI parity

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/references/cli-dispatch.md`

_Importance: 5 · Confidence: 1_
