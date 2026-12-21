---
type: Search
title: Searched for session-transfer across Hermes profiles
description: search_files tool scanned /Users/davec/.hermes/profiles for pattern "session-transfer"
resource: agentmemory://observation/obs_mt9ykctk_53673d26c260
tags: ["session-transfer", "Hermes Agent", "config.yaml skill configuration", "SKILL.md documentation", "search"]
timestamp: 2026-08-26T10:35:50.117220+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 5
confidence: 1
---
# Summary

A content search for "session-transfer" was run across the Hermes profiles directory. It located the session-transfer skill definition in numerous config.yaml backups and current configs, three SKILL.md documentation files, and session logs referencing the Hermes Agent by Nous Research. The consistent command pattern points to transfer_session.py as the session-transfer entry point.

## Facts
- Search found 50 matches across multiple config.yaml files, SKILL.md files, and session request dumps
- session-transfer config appears under key "session-transfer:" with command: python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py
- Matches found in profiles: systems, cc, default, ai, plus their backup variants (.bak, .bak.pre-cwd-restore, .bak.pre-systems-cwd, timestamped backups)
- SKILL.md files exist at default/skills/rare/session-transfer/SKILL.md, cc/skills/rare/session-transfer/SKILL.md, systems/skills/rare/session-transfer/SKILL.md
- Session request dump JSONs mention Hermes Agent by Nous Research and blocked SOUL.md content
- Some backup filenames contain [REDACTED_SECRET]

## Concepts
- session-transfer
- Hermes Agent
- config.yaml skill configuration
- SKILL.md documentation

## Files
- `/Users/davec/.hermes/profiles/systems/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/default/skills/rare/session-transfer/SKILL.md`
- `/Users/davec/.hermes/profiles/cc/skills/rare/session-transfer/SKILL.md`
- `/Users/davec/.hermes/profiles/systems/skills/rare/session-transfer/SKILL.md`

_Importance: 5 · Confidence: 1_
