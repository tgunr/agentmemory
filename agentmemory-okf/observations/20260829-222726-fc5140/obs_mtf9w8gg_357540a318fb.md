---
type: CommandRun
title: Located hermes_home and profiles_root function definitions
description: Searched hermes_cli/ and hermes_constants.py for path resolution functions
resource: agentmemory://observation/obs_mtf9w8gg_357540a318fb
tags: ["hermes CLI", "配置路径解析 / configuration path resolution", "Python function definition lookup", "commandrun"]
timestamp: 2026-08-30T03:51:50.987913+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

Ran grep and python import checks to find where get_hermes_home, _get_default_hermes_home, and _get_profiles_root are defined. The functions are spread across hermes_cli/sessions_cmd.py, hermes_cli/profiles.py, and hermes_constants.py, with hermes_constants.py residing in the hermes-agent directory. This matters for understanding which module owns the canonical Hermes home directory path resolution.

## Facts
- hermes_cli/sessions_cmd.py:34 defines get_hermes_home()
- hermes_cli/profiles.py:276 defines _get_profiles_root() -> Path
- hermes_cli/profiles.py:290 defines _get_default_hermes_home() -> Path
- hermes_constants.py:114 defines get_hermes_home() -> Path
- hermes_constants.py is located at /Users/davec/.hermes/hermes-agent/hermes_constants.py

## Concepts
- hermes CLI
- 配置路径解析 / configuration path resolution
- Python function definition lookup

## Files
- `hermes_cli/sessions_cmd.py`
- `hermes_cli/profiles.py`
- `hermes_constants.py`

_Importance: 5 · Confidence: 1_
