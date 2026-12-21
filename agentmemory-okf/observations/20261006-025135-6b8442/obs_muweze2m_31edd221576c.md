---
type: CommandRun
title: Added audit-context quick command to Hermes config
description: Modified ~/.hermes/config.yaml to insert audit-context entry before classify anchor
resource: agentmemory://observation/obs_muweze2m_31edd221576c
tags: ["YAML configuration editing", "Hermes agent quick_commands", "repo audit script integration", "commandrun"]
timestamp: 2026-10-06T08:26:03.643572+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

A Python script modified ~/.hermes/config.yaml by inserting a new audit-context quick_command entry before the classify anchor. The entry references ~/.hermes/skills/software-development/project-context/scripts/audit_repo.py with a repo-path argument. The YAML was validated, confirming 30 total quick_commands and the new entry present. A timestamped backup was created before the change.

## Facts
- Backed up config.yaml to config.yaml.bak-*-audit-context before editing
- Inserted audit-context block with args_hint [repo-path], command running audit_repo.py "$1", description "Audit a repo and draft its AGENTS.md map", type exec
- YAML validated successfully; total quick_commands is now 30
- Block inserted immediately before the classify quick_command anchor
- Command exited with code 0

## Concepts
- YAML configuration editing
- Hermes agent quick_commands
- repo audit script integration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
