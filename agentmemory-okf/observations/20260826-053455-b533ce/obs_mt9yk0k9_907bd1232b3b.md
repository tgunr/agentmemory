---
type: Search
title: Found session-transfer skill and config integration
description: Search of ~/.hermes returned 18 matches for session-transfer
resource: agentmemory://observation/obs_mt9yk0k9_907bd1232b3b
tags: ["Hermes session transfer", "skill configuration", "Python script", "profile migration", "search"]
timestamp: 2026-08-26T10:35:34.230725+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 3
confidence: 1
---
# Summary

A content search for session-transfer found the skill definition, documentation, and config integration under ~/.hermes. The results show how to register and invoke a script that transfers a session between Hermes profiles.

## Facts
- Search returned 18 matches across 4 files under ~/.hermes.
- /Users/davec/.hermes/config.yaml line 635 contains a session-transfer entry referencing ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py with $1 $2.
- The skill is documented in /Users/davec/.hermes/skills/rare/session-transfer/SKILL.md and its quick-command reference.
- Command usage is /session-transfer <session_id> <source_profile> <target_profile> or python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py <session_id> <source> <target>.
- Examples include /session-transfer 20260706_175108_cf5f08 default cc and /session-transfer 20260705_094146_58ca35 work develop.

## Concepts
- Hermes session transfer
- skill configuration
- Python script
- profile migration

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-agent/SKILL.md`
- `/Users/davec/.hermes/skills/rare/session-transfer/SKILL.md`
- `/Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md`

_Importance: 3 · Confidence: 1_
