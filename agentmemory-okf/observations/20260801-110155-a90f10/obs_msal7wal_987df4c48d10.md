---
type: CommandRun
title: Diagnose Hermes profile config path and root config usage
description: Checked whether profile configs merge with root config
resource: agentmemory://observation/obs_msal7wal_987df4c48d10
tags: ["Hermes profile config", "HERMES_PROFILE", "config path resolution", "commandrun"]
timestamp: 2026-08-01T16:30:17.620732+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

The diagnostic command searched config.py for profile and merge-related terms, then queried the active config path. Even with HERMES_PROFILE unset, Hermes resolved to the ai profile config, while the root config still defines providers and fallback providers. The shown grep output alone does not establish whether profile configs inherit or merge root settings.

## Facts
- grep matches in hermes_cli/config.py referenced HERMES_HOME, HERMES_PROFILE, HERMES_CONFIG, HERMES_ENV, profile namespaces, and config-path logic, but no visible merge/inheritance logic in the shown results.
- With HERMES_PROFILE unset, get_config_path() returned /Users/davec/.hermes/profiles/ai/config.yaml.
- ~/.hermes/config.yaml contains providers at line 6 and fallback_providers at line 84.

## Concepts
- Hermes profile config
- HERMES_PROFILE
- config path resolution

## Files
- `/Volumes/AI/hermes-agent/hermes_cli/config.py`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`

_Importance: 4 · Confidence: 1_
