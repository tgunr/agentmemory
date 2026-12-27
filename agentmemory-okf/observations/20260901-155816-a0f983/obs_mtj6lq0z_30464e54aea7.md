---
type: Error
title: Blocked curator write to session-consolidation skill
description: Attempted to save export-format notes to a user-owned skill that autonomous curation cannot modify
resource: agentmemory://observation/obs_mtj6lq0z_30464e54aea7
tags: ["skill curation", "ChatGPT export format", "Abacus.ai API export", "agent memory search", "error"]
timestamp: 2026-09-01T21:30:46.391820+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 4
confidence: 1
---
# Summary

An attempt to persist detailed ChatGPT and Abacus.ai export-format notes into references/chatgpt-abacus-formats.md was blocked by the skill curation guard. The target skill is user-owned rather than curator-managed, so the write cannot proceed until it is explicitly adopted. The captured notes remain useful for future export conversion work and for the curator adoption step.

## Facts
- Attempted write_file to references/chatgpt-abacus-formats.md documenting ChatGPT new split export format and Abacus.ai API export chain.
- Write was refused because skill 'session-consolidation' is not curator-managed (created_by=None); user-owned skills are off-limits to autonomous curation.
- Remediation is to run 'hermes curator adopt session-consolidation' to opt the skill into curator management.
- Documented ChatGPT export layout: outer zip User Online Activity/ containing nested Conversations__*-chatgpt-0001.zip, inner files include conversations-000.json chunks, library_files.json, user.json, conversation_asset_file_names.json and file blobs.
- ChatGPT conversation keys include conversation_id, title, create_time in epoch seconds, mapping tree, current_node, is_archived and gizmo_type; active branch is walked from current_node to root via parent, with leaf fallback.
- Message filtering keeps only user and assistant roles; skips thoughts, reasoning_recap, visually hidden messages, and must guard parts metadata that may be null.
- Abacus.ai export uses api.abacus.ai/api/v1/action with an apiKey header, not Bearer or X-Api-Key; chain is listProjects, listDeployments, listDeploymentConversations, then getDeploymentConversation.
- Abacus.ai BOT messages often have empty text with content in segments such as text, markdown, code, image_url and attachments; 403 Invalid API Key can also indicate scope limits or malformed quoting, so verify with listProjects and check exact bytes sent.
- Verification uses POST http://127.0.0.1:3111/agentmemory/search with a Bearer token from ~/.agentmemory/.env; port 8880 does not exist, 3111 is correct.

## Concepts
- skill curation
- ChatGPT export format
- Abacus.ai API export
- agent memory search

## Files
- `references/chatgpt-abacus-formats.md`

_Importance: 4 · Confidence: 1_
