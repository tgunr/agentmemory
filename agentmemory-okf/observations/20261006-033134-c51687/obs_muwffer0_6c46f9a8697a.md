---
type: CommandRun
title: Explore ~/.hermes directory and hermes defaults domain
description: execute_code ran bash to search for p_f23c1670 and list hermes config
resource: agentmemory://observation/obs_muwffer0_6c46f9a8697a
tags: ["hermes desktop", "macOS defaults domains", "~/.hermes directory structure", "commandrun"]
timestamp: 2026-10-06T08:38:31.016637+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 3
confidence: 1
---
# Summary

The agent ran a bash command via execute_code to investigate the Hermes desktop application's local state. It searched for a specific identifier "p_f23c1670" across Hermes config and data files, listed the ~/.hermes/ directory structure, and queried macOS defaults domains, revealing the bundle identifier com.nousresearch.hermes.

## Facts
- Bash command searched for string "p_f23c1670" in ~/.hermes/desktop, ~/.hermes/*.json, and ~/.hermes/*.sqlite* with no matches found
- Directory listing of ~/.hermes/ shows entries including SOUL.md, auth.json, config.yaml, credentials, desktop, gateway, hermes-agent, hooks, image_cache, and multiple config.yaml.bak backups
- macOS defaults domain for hermes is "com.nousresearch.hermes"
- Command completed with exit code 0 and no errors

## Concepts
- hermes desktop
- macOS defaults domains
- ~/.hermes directory structure

## Files
- `~/.hermes/`
- `~/.hermes/config.yaml`
- `~/.hermes/auth.json`

_Importance: 3 · Confidence: 1_
