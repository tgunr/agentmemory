---
type: CommandRun
title: Hermes project-switch smoke test across all profiles
description: Terminal command verifying `projects.py use coins` works for every hermes profile
resource: agentmemory://observation/obs_mtd8bmtr_c20506ef12cf
tags: ["hermes profiles", "project switching", "smoke test", "profil de hermes", "commandrun"]
timestamp: 2026-08-28T17:32:17.862821+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 5
confidence: 1
---
# Summary

A smoke test verified that the projects.py script can switch to the 'coins' project across all nine hermes profiles. Each profile used a copied registry file and a session ID from the reference state database. Every profile succeeded, confirming consistent project-switch behavior environment-wide.

## Facts
- Copied ~/.hermes/profiles/cc/state.db to /tmp/state_ref.db and projects.yaml to /tmp/reg_ref.yaml
- Looped over profiles: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- For each profile, ran ~/.hermes/profiles/{p}/skills/productivity/projects/scripts/projects.py use coins with session from state.db and note "smoke {p}"
- All 9 profiles returned "OK" (output contained "Now using project 'coins'")
- Exit code 0, no errors

## Concepts
- hermes profiles
- project switching
- smoke test
- profil de hermes

## Files
- `~/.hermes/profiles/cc/state.db`
- `~/.hermes/profiles/cc/projects.yaml`
- `/tmp/state_ref.db`
- `/tmp/reg_ref.yaml`
- `~/.hermes/profiles/{p}/skills/productivity/projects/scripts/projects.py`

_Importance: 5 · Confidence: 1_
