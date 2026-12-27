---
type: CommandRun
title: List ~/.hermes contents and find state/desktop files
description: Explored Hermes home directory for desktop state candidates
resource: agentmemory://observation/obs_mtydoc12_8017cadf9e71
tags: ["Hermes state files", "desktop state discovery", "commandrun"]
timestamp: 2026-09-12T12:45:18.174602+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Inspected the Hermes home directory to locate desktop state files. Found SQLite state.db, gateway_state.json, email-triage-state.json, and a desktop/ directory among desktop-ssh and desktop-plugins. Numerous config backups and a large debug log also present.

## Facts
- ~/.hermes/ contains state.db (SQLite), gateway_state.json, email-triage-state.json
- Desktop-related paths found: desktop/, desktop-ssh/, desktop-plugins/
- agentmemory_observer_debug.log is ~19MB and recently modified
- Many config.yaml backups exist (bak, corrupt, optimize variants)
- ~/.hermes/.git exists; .env present (credentials)

## Concepts
- Hermes state files
- desktop state discovery

## Files
- `~/.hermes/state.db`
- `~/.hermes/gateway_state.json`
- `~/.hermes/email-triage-state.json`
- `~/.hermes/desktop`

_Importance: 3 · Confidence: 1_
