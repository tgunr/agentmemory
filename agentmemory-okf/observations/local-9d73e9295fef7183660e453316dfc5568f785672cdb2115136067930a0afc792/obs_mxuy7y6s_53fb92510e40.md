---
type: CommandRun
title: Checked command_allowlist in hermes config
description: grep output from ~/.hermes/config.yaml lines 158-166
resource: agentmemory://observation/obs_mxuy7y6s_53fb92510e40
tags: ["command allowlist", "hermes config", "CUA commands", "commandrun"]
timestamp: 2026-12-19T21:48:10.324500+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

A terminal command was run to inspect the command_allowlist section of ~/.hermes/config.yaml. The output confirms that several CUA (computer-use agent) background commands plus execute_code are permitted. This matters for understanding which tool operations are authorized in the environment.

## Facts
- command_allowlist is defined in ~/.hermes/config.yaml at line 158
- Allowed commands include cua:click:background, cua:double_click:background, cua:key:background, cua:scroll:background, cua:set_value:background, cua:type:background, cua:type:foreground
- execute_code is also in the allowlist
- Command exit code was 0 with no error

## Concepts
- command allowlist
- hermes config
- CUA commands

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
