---
type: file_edit
title: Patched hermes-service-debugging SKILL.md with viewer-tab-empty reference
description: Skill documentation patch adding a cross-reference for a second viewer debugging scenario
resource: agentmemory://observation/obs_mrtmxz1j_8bdbe98255ad
tags: ["skill documentation maintenance", "viewer debugging", "null fetch treated as empty loader bug", "kv.list / kv.get KV.summaries fan-out", "HTML src vs API dist build separation", "browser + curl reproduction", "file_edit"]
timestamp: 2026-07-20T19:46:28.898357+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

A skill-maintenance patch extended the hermes-service-debugging skill's reference index with a second debugging playbook for the viewer tab-empty case. The existing Token Savings 0% and Graph tab blank guidance was preserved unchanged. This keeps the skill's debugging documentation discoverable for future incidents.

## Facts
- skill_manage action=patch on skill 'hermes-service-debugging' succeeded with 1 replacement in SKILL.md.
- The new_string appends a pointer to references/viewer-tab-empty-but-dashboard-populated.md alongside the existing references/viewer-dashboard-stuck-at-zero.md pointer.
- The added reference covers the "dashboard shows N but a tab is empty" loader bug: tab loader trusts a null fetch as empty, kv.list returns [] without throwing, and N×parallel kv.get(KV.summaries) fan-out fragility.
- It also documents the HTML-ships-from-src / API-ships-from-dist distinction and the browser + curl repro approach.
- Existing content retained: "Token Savings 0%" formula (toy ratio only positive past ~25 obs/session average), "Graph tab blank" diagnosis tree (401/503/500 with api() swallowing the response), silent-failure pattern in src/viewer/index.html:1249.

## Concepts
- skill documentation maintenance
- viewer debugging
- null fetch treated as empty loader bug
- kv.list / kv.get KV.summaries fan-out
- HTML src vs API dist build separation
- browser + curl reproduction

## Files
- `references/viewer-tab-empty-but-dashboard-populated.md`
- `references/viewer-dashboard-stuck-at-zero.md`
- `src/viewer/index.html`

_Importance: 3 · Confidence: 1_
