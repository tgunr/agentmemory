---
type: Error
title: Skill patch refused: productivity-tools not curator-managed
description: Attempted patch to references/himalaya.md failed due to skill ownership restrictions
resource: agentmemory://observation/obs_mtkbaw1i_c9cbf4db94b8
tags: ["Himalaya CLI email search", "field-prefixed IMAP queries", "Apple Mail mailbox grep", "skill curator adoption", "user-owned skill ownership", "error"]
timestamp: 2026-09-02T16:30:05.232621+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 4
confidence: 1
---
# Summary

A skill_manage patch to references/himalaya.md for productivity-tools failed before any change was written. The tool refused autonomous curation because the skill is user-owned and not curator-managed. The proposed documentation would clarify Himalaya search syntax and fallback to Apple Mail when the default IMAP account lacks mail.

## Facts
- skill_manage patch operation attempted to modify references/himalaya.md for skill productivity-tools, replacing the Search Emails section with guidance about field-prefixed himalaya envelope list queries.
- The patch was refused before applying: error says Refusing background curator patch for skill 'productivity-tools': the skill is not curator-managed (created_by=None). User-owned skills are off-limits to autonomous curation.
- Required recovery is to run `hermes curator adopt productivity-tools` to opt the skill in.
- Proposed guidance states bare search terms are parse errors (`expected 'after'`); examples show himalaya envelope list anker as wrong and field-prefixed forms like from john@example.com subject meeting as correct.
- Proposed guidance says empty results often mean the wrong store, not missing mail; himalaya only uses the IMAP account in ~/.config/himalaya/config.toml (default), and if field-prefixed searches return nothing the apple-mail skill should be used to grep ~/Library/Mail/V10/ instead of retrying himalaya variants.

## Concepts
- Himalaya CLI email search
- field-prefixed IMAP queries
- Apple Mail mailbox grep
- skill curator adoption
- user-owned skill ownership

## Files
- `references/himalaya.md`

_Importance: 4 · Confidence: 1_
