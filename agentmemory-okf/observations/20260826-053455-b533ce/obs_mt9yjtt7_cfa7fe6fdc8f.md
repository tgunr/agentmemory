---
type: FileRead
title: Read session-transfer skill: quick command integration reference
description: Documentation on registering /session-transfer quick command across Hermes profiles
resource: agentmemory://observation/obs_mt9yjtt7_cfa7fe6fdc8f
tags: ["Hermes quick commands", "session-transfer", "profile config.yaml", "session migration", "cross-profile transfer", "YAML configuration", "fileread"]
timestamp: 2026-08-26T10:35:25.481750+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 3
confidence: 1
---
# Summary

Read the quick-command-integration reference for the session-transfer skill, which documents how to register the `/session-transfer` exec quick command in global and per-profile Hermes config.yaml files and how to invoke it with session_id, source_profile, and target_profile. This matters for wiring cross-profile session migration into daily workflow and verifying the command is registered.

## Facts
- Quick command config lives under `quick_commands` in a profile's config.yaml (global: ~/.hermes/config.yaml; per-profile: ~/.hermes/profiles/<name>/config.yaml)
- Command definition: `session-transfer: {command: "python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py $1 $2 $3", type: exec}`
- Invocation syntax: `/session-transfer <session_id> <source_profile> <target_profile>`
- `session_id` comes from `hermes sessions list`; use "default" as source_profile for the global state.db
- Examples: `/session-transfer 20260706_175108_cf5f08 default cc` and `/session-transfer 20260705_094146_58ca35 work develop`
- Documented setup script uses yaml.safe_load/yaml.dump to merge quick_cmd into global config and every directory under ~/.hermes/profiles; note the script shows `\$1` escaping inside the python string
- Verification: `hermes --help | grep session-transfer`, or type `/session-transfer` + Tab in a Hermes session for completion
- Source path: /Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md

## Concepts
- Hermes quick commands
- session-transfer
- profile config.yaml
- session migration
- cross-profile transfer
- YAML configuration

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md`
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/<profile>/config.yaml`
- `~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py`

_Importance: 3 · Confidence: 1_
