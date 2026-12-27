---
type: CommandRun
title: Patched shell-command-patterns skill with shell state pitfalls
description: skill_manage patch added cross-call shell state and syntax warnings
resource: agentmemory://observation/obs_mthi9vv6_1a29ccecc9e2
tags: ["shell state persistence", "skill management", "bash syntax", "API key debugging", "/tmp script preference", "commandrun"]
timestamp: 2026-08-31T17:21:57.136726+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched the shell-command-patterns skill, adding a cross-call shell state pitfall section warning that terminal calls run in fresh shells and variables do not persist. It also notes auth failures from truncated keys can be misdiagnosed, flags a bash redirect syntax error on for-loops, and reinforces writing scripts to /tmp/*.sh.

## Facts
- Patched SKILL.md in skill 'shell-command-patterns' (1 replacement) via skill_manage
- Each terminal call runs in a fresh shell; shell variables do not persist across calls (only cwd/env survive)
- KEY must be re-set inline or passed literally in every call that needs it
- curl 403/401 with empty/truncated variable can look like invalid credential; verify with printf '%s' "$KEY" | wc -c before diagnosing
- for f in a b 2>/dev/null; do is a bash syntax error; redirect belongs on inner loop commands
- Preference: write non-trivial shell sequences to /tmp/*.sh, never /var/folders/**

## Concepts
- shell state persistence
- skill management
- bash syntax
- API key debugging
- /tmp script preference

## Files
- `shell-command-patterns/SKILL.md`

_Importance: 5 · Confidence: 1_
