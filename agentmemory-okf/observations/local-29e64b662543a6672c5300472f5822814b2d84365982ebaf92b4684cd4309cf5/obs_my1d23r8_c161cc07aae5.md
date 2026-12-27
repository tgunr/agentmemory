---
type: CommandRun
title: Terminal check reveals consolidated-okf path referenced by multiple skills
description: post_tool_call hook output from terminal command
resource: agentmemory://observation/obs_my1d23r8_c161cc07aae5
tags: ["OKF bundle consolidation", "session-consolidation skill", "kilo-agentmemory-integration skill", "hermes-conversation-export skill", "agentmemory-reorg-recovery skill", "commandrun"]
timestamp: 2026-12-24T09:30:08.900361+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 5
confidence: 1
---
# Summary

A terminal command checked for the existence of /home/davec/data/consolidated-okf and searched SKILL.md files for references. The directory does not exist, but /home/davec/data/okf/bundle does. Multiple productivity and integration skills reference the consolidated-okf paths for bundle storage, import manifests, and agentmemory synchronization.

## Facts
- /home/davec/data/consolidated-okf does not exist
- /home/davec/data/okf/bundle exists and is owned by davec:davec
- session-consolidation SKILL.md references ~/data/consolidated-okf/bundle/ and import-manifest.json
- hermes-conversation-export SKILL.md references ~/data/consolidated-okf/bundle/ for merged output
- agentmemory-reorg-recovery SKILL.md references bundle/*.md posted to /agentmemory/remember, idempotent via indexed.json
- kilo-agentmemory-integration SKILL.md references bundle (~750+ docs), nightly.log, and okf_to_agentmemory.py script
- kilocode skill directory exists under /home/davec/.hermes/skills
- Command completed successfully in 1582ms with exit code 0

## Concepts
- OKF bundle consolidation
- session-consolidation skill
- kilo-agentmemory-integration skill
- hermes-conversation-export skill
- agentmemory-reorg-recovery skill

## Files
- `/home/davec/data/okf/bundle`
- `/home/davec/.hermes/skills/productivity/session-consolidation/SKILL.md`
- `/home/davec/.hermes/skills/productivity/hermes-conversation-export/SKILL.md`
- `/home/davec/.hermes/skills/productivity/agentmemory-reorg-recovery/SKILL.md`
- `/home/davec/.hermes/skills/integrations/kilo-agentmemory-integration/SKILL.md`

_Importance: 5 · Confidence: 1_
