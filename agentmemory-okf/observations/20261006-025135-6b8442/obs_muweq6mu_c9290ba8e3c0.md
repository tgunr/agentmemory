---
type: CommandRun
title: Inspected Hermes quick_commands and audit-profile references
description: Ran terminal grep/ls to enumerate slash commands and audit-profile config across Hermes directories
resource: agentmemory://observation/obs_muweq6mu_c9290ba8e3c0
tags: ["Hermes quick_commands configuration", "hermes-config-audit skill", "curator ledger", "commandrun"]
timestamp: 2026-10-06T08:18:54.096189+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

Investigated the Hermes agent configuration to enumerate available quick_commands and locate any audit-profile configuration. Found 12 configured quick commands in ~/.hermes/config.yaml, a single command file (classify.md), and historical audit-profile references confined to the curator ledger rather than active config files.

## Facts
- quick_commands block starts at line 888 in ~/.hermes/config.yaml and runs through line 928
- Defined quick commands: action, am, apply, apply-show, classify, coding, general, llamacpp-swap, mini-restore, mini-suspend, model-switch, optimize
- Only one slash-command file found: ~/.config/kilo/command/classify.md
- audit-profile/audit_profile grep matched only ~/.hermes/skills/.curator_ledger.jsonl line 82, a curator patch entry for hermes-config-audit dated 2026-08-27
- Curator ledger references hermes-config-audit SKILL.md, slow-compression-diagnosis.md, audit_profile_defaults.py, and sync_profile_configs.py

## Concepts
- Hermes quick_commands configuration
- hermes-config-audit skill
- curator ledger

## Files
- `~/.hermes/config.yaml`
- `~/.config/kilo/command/classify.md`
- `~/.hermes/skills/.curator_ledger.jsonl`

_Importance: 5 · Confidence: 1_
