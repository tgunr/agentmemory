---
type: FileRead
title: Read Hermes developer config.yaml (lines 590-629)
description: /Users/davec/.hermes/profiles/develop/config.yaml
resource: agentmemory://observation/obs_mt4i60sx_4436b7fe8efb
tags: ["Hermes config", "command allowlist", "security settings", "quick commands", "fileread"]
timestamp: 2026-08-22T14:57:56.621896+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

Read a slice of the Hermes developer profile config.yaml covering command allowlist, quick command definitions, hooks auto-accept, and security settings. The file is larger than the shown slice (1014 lines), so remaining configuration was not captured. No secrets were present in this excerpt.

## Facts
- File has 1014 total lines; lines 590-629 shown, truncated (use offset=630 to continue)
- destructive_slash_confirm: false
- command_allowlist: SQL DROP, execute_code, script execution via heredoc, script execution via -e/-c flag, shell command via -c/-lc flag
- quick_commands defined: route, session-merge, session-move, project-list, project-stats, project-detect, session-transfer
- hooks_auto_accept: false
- security settings: allow_private_urls=false, redact_secrets=true, tirith_enabled=true, tirith_path=tirith, tirith_timeout=5
- File size: 25438 bytes; is_binary=false

## Concepts
- Hermes config
- command allowlist
- security settings
- quick commands

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
