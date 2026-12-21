---
type: CommandRun
title: Verified removal of terminal.cwd from hermes config
description: post_tool_call hook checking config.yaml state
resource: agentmemory://observation/obs_mtk2sexk_d0ec51f97590
tags: ["hermes config", "terminal configuration", "YAML config cleanup", "commandrun"]
timestamp: 2026-09-02T12:31:46.324079+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 5
confidence: 1
---
# Summary

Ran a verification command to confirm the cwd key was removed from the terminal section of the hermes config.yaml. The config parses correctly, terminal.cwd resolves to the default '.', and cwd is no longer present among terminal keys, indicating the config cleanup succeeded.

## Facts
- Config file: /Users/davec/.hermes/config.yaml
- terminal: section exists at line 152 with keys backend, modal_mode, timeout, env_passthrough, home_mode, shell_init_files
- cwd key is ABSENT from terminal config — cleanup confirmed
- hermes config get terminal.cwd returns . (default, not a configured value)
- YAML still parses successfully; terminal keys list does not include cwd

## Concepts
- hermes config
- terminal configuration
- YAML config cleanup

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
