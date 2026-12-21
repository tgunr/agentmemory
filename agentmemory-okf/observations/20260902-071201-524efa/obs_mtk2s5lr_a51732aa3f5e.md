---
type: CommandRun
title: Hermes config edit blocked by security policy
description: post_tool_call hook intercepted a patch attempt on ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mtk2s5lr_a51732aa3f5e
tags: ["Hermes config", "security-sensitive configuration", "configuration management", "commandrun"]
timestamp: 2026-09-02T12:31:34.235085+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 5
confidence: 1
---
# Summary

A patch tool call tried to modify the Hermes terminal configuration by deleting the cwd field, but the system blocked the write because the config file is security-sensitive. The agent is prohibited from editing it and must direct the user to manual editing or the hermes config command instead.

## Facts
- Tool: patch, mode: replace, target path: /Users/davec/.hermes/config.yaml
- Change attempted: removed "cwd: /Users/davec" from terminal config section
- Error returned: "Refusing to write to Hermes config file" — agent cannot modify security-sensitive configuration
- Suggested remediation: edit ~/.hermes/config.yaml directly or run 'hermes config'

## Concepts
- Hermes config
- security-sensitive configuration
- configuration management

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
