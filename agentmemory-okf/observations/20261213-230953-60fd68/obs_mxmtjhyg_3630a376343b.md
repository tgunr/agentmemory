---
type: file_write
title: Write architectural documentation for hermes-bots plugin
description: Documentation of Agents tab roster model, sections, and state management
resource: agentmemory://observation/obs_mxmtjhyg_3630a376343b
tags: ["desktop plugin architecture", "state synchronization", "metadata management", "hierarchical grouping", "hermes-bots", "file_write"]
timestamp: 2026-12-14T05:15:01.672920+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 7
confidence: 1
---
# Summary

The agent documented the internal architecture of the hermes-bots desktop plugin. This includes how agent membership, section grouping, and state persistence are handled across different storage mechanisms (profile.yaml vs plugin storage).

## Facts
- The hermes-bots desktop plugin is located at `apps/desktop/src/plugins/hermes-bots/`.
- Roster grouping uses two axes: Automatic sections (gateway connections) and User sections (named folders).
- Membership is stored on the ITEM: bots use `ui_meta.hermes-bots` in `profile.yaml`, while group chats use sectionId in plugin storage.
- Section lists (ids, names, order) are stored in plugin storage under `bot-sections-v1` and do not sync across machines.
- The "Unassigned" state is a fallback for bots without a section and cannot be renamed/deleted.
- Configuration distinction: `profile.yaml` contains UI meta, while `config.yaml` contains model and gateway settings.

## Concepts
- desktop plugin architecture
- state synchronization
- metadata management
- hierarchical grouping
- hermes-bots

## Files
- `apps/desktop/src/plugins/hermes-bots/user-sections.ts`
- `apps/desktop/src/plugins/hermes-bots/roster-pane-sections.tsx`
- `apps/desktop/src/plugins/hermes-bots/roster-sections.tsx`

_Importance: 7 · Confidence: 1_
