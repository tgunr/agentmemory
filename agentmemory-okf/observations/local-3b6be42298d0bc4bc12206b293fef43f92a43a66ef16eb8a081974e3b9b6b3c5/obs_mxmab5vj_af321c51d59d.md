---
type: CommandRun
title: Diff of Hermes config files vs backups
description: Compared ~/.hermes/config.yaml and profile configs against /tmp backups
resource: agentmemory://observation/obs_mxmab5vj_af321c51d59d
tags: ["YAML config migration", "Hermes profiles", "config diff", "commandrun"]
timestamp: 2026-12-13T20:16:40.063354+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal diff compared current Hermes configuration files against backups. The changes are dominated by YAML indentation/list normalization plus some content deltas such as removal of the discord block in the main config, addition of lazy loading for spotify in the ai profile, and provider/model differences in the cc profile. The truncated output prevents a complete audit of all profile changes.

## Facts
- Command ran in ~/.hermes comparing config.yaml and six profile configs (ai, cc, designer, ollama, systems, worker) to /tmp backups
- config.yaml shows indentation normalization of tool lists (homeassistant, cua:*, execute_code, hermes update, overwrite, script/shell execution)
- config.yaml discord block present in backup but absent in current file
- profiles/ai/config.yaml shows indentation changes in system, shared-skills, toolsets, platforms, capabilities, and spotify lists
- profiles/ai/config.yaml adds lazy: true under spotify and a -y flag entry
- profiles/cc/config.yaml shows indentation changes plus model and provider (kilocode/nous) differences
- Output was truncated; full diff not shown for all profiles

## Concepts
- YAML config migration
- Hermes profiles
- config diff

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`

_Importance: 4 · Confidence: 1_
