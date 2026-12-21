---
type: Error
title: skill_manage patch refused: SKILL.md must be read first
description: Background curator patch to agentmemory-hermes-bridge blocked by read-before-write guard
resource: agentmemory://observation/obs_mrylihpv_62a7515275c7
tags: ["skill_manage patch", "read-before-write guard", "skill_view", "background curator", "agentmemory-hermes-bridge skill", "Hermes bridge", "iii-sdk", "hook scripts", "error"]
timestamp: 2026-07-24T07:05:17.842992+00:00
source: agentmemory
session_id: 20260723_164525_968008
importance: 4
confidence: 1
---
# Summary

A background curator attempted to append a References section to the agentmemory-hermes-bridge skill via skill_manage patch, but the write was refused because SKILL.md had not been loaded in the same review turn. To retry, the agent must first call skill_view(name) (or skill_view with file_path for the specific reference file) and then re-issue the patch using the freshly returned content. The intended edit documents three reference files and preserves existing safety rules about request-body whitelisting, avoiding iii-sdk imports in hook scripts, and protecting AGENTMEMORY_SECRET on plaintext HTTP.

## Facts
- Action: patch on skill 'agentmemory-hermes-bridge'; result: success=false with error "_read_before_write_required": true.
- Guard message: refusing background curator patch because the current SKILL.md content was not loaded in this review turn; must call skill_view(name) for SKILL.md (or skill_view(name, file_path=...) for a supporting file), then retry the write using returned content.
- Attempted new_string appended a "## References" section listing references/agentmemory-actions.md (action schema, code locations, unblocking behavior), references/hermes-quick-commands.md (extracted Hermes config schema and add-new-command steps), and references/hermes-plugin.md (plugin hook list, env contract, REST client pattern).
- Existing guidance that remains unchanged: do not pass raw request bodies directly from REST handlers into sdk.trigger() — whitelist fields first; do not import iii-sdk in hook scripts (standalone Node scripts calling HTTP); AGENTMEMORY_SECRET over plaintext HTTP to non-loopback leaks on the wire — warn once and prefer HTTPS/tunnel.

## Concepts
- skill_manage patch
- read-before-write guard
- skill_view
- background curator
- agentmemory-hermes-bridge skill
- Hermes bridge
- iii-sdk
- hook scripts
- AGENTMEMORY_SECRET

## Files
- `SKILL.md`
- `references/agentmemory-actions.md`
- `references/hermes-quick-commands.md`
- `references/hermes-plugin.md`

_Importance: 4 · Confidence: 1_
