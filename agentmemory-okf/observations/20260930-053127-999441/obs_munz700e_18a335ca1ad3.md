---
type: file_edit
title: Added shell_init_files entry to Hermes config.yaml
description: Set terminal.shell_init_files to source profile_cwd_sync.sh via Python YAML edit
resource: agentmemory://observation/obs_munz700e_18a335ca1ad3
tags: ["YAML config editing", "shell_init_files", "terminal shell initialization", "cwd sync profile script", "file_edit"]
timestamp: 2026-09-30T10:41:55.401521+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 5
confidence: 1
---
# Summary

The agent programmatically loaded ~/.hermes/config.yaml, added a terminal.shell_init_files entry pointing to ~/.hermes/scripts/profile_cwd_sync.sh, and rewrote the file via yaml.safe_dump. Verification by grep shows the key now exists at line 232. This configures the terminal tool to source the cwd-sync profile script on shell init.

## Facts
- Config file: /Users/davec/.hermes/config.yaml
- Set cfg['terminal']['shell_init_files'] = ['/Users/davec/.hermes/scripts/profile_cwd_sync.sh']
- Rewrote file with yaml.safe_dump(cfg, f, sort_keys=False, default_flow_style=False)
- grep confirmed shell_init_files at line 232; exit code 0
- Uses yaml.safe_load/safe_dump round-trip, which drops YAML comments and may alter formatting

## Concepts
- YAML config editing
- shell_init_files
- terminal shell initialization
- cwd sync profile script

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/scripts/profile_cwd_sync.sh`

_Importance: 5 · Confidence: 1_
