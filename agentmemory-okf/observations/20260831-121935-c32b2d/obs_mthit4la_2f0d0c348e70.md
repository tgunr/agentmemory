---
type: file_write
title: Grok to Hermes merge plan created
description: Proposed plan for merging Grok conversations into Hermes memory and projects
resource: agentmemory://observation/obs_mthit4la_2f0d0c348e70
tags: ["AgentMemory facets", "OKF frontmatter tags", "Hermes session DB", "project merge", "grok_archive", "script dry-run", "file_write"]
timestamp: 2026-08-31T17:36:54.906459+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 6
confidence: 1
---
# Summary

The agent wrote a proposed Grok-to-Hermes merge plan after analyzing conversation buckets and existing Hermes projects. It favors low-risk AgentMemory faceting and selective project merges for Leveler and CarltonCrafted, while avoiding invasive session DB injection. The plan is staged for review and approval with tagging, archive, and verification phases.

## Facts
- Plan saved to /Users/davec/.hermes/plans/grok-merge-plan.md, 5316 bytes, verified, status proposed awaiting approval.
- Recommendation: merge at the AgentMemory knowledge layer and partially at the Hermes Desktop Projects layer; do not inject foreign conversations into per-profile session databases.
- All 9 Hermes profiles use the same AgentMemory instance at localhost:3111, and 121 Grok conversations are already indexed as okf-grok-* memories.
- Missing knowledge-layer work is facets linking Grok conversations to domains such as project:leveler, project:carltoncrafted, project:ranch, project:ai-dev, and project:shop.
- Only Leveler /Volumes/projects/Epoxy/Leveler with 9 conversations and CarltonCrafted /Volumes/projects/CarltonCrafted with 7 conversations have real project matches; CarltonCrafted is not yet a Hermes project.
- Conversation buckets: leveler 9, carltoncrafted 7, ranch 9, ai-dev 17, shop 2-5, cooking 12, autos 7, audio 6, chatter 13, history-trivia 4, pets 2, finance 2, aviation 1, and misc 33.
- Remaining non-project conversations should use a grok_archive project or subfolders; cooking 12 is recommended as an archive subfolder rather than a project.
- The 17 Grok projects have zero conversation links, zero file references, and null computer_root_* fields, so they are image-tool shells needing no merge.
- Execution includes ~/.hermes/scripts/grok_tag.py to assign buckets, update OKF frontmatter tags, and call the AM HTTP API at localhost:3111 to facet okf-grok-* memories; a dry-run mapping should be reviewed before applying.
- Phase 2 copies rather than moves 9 plus 7 OKF docs into grok-knowledge/ folders with generated INDEX.md files, while canonical copies stay in ~/data/consolidated-okf/bundle/ for the flat-layout indexer.
- Verification should query each bucket through AM facets and compare counts to the expected mapping.

## Concepts
- AgentMemory facets
- OKF frontmatter tags
- Hermes session DB
- project merge
- grok_archive
- script dry-run

## Files
- `/Users/davec/.hermes/plans/grok-merge-plan.md`
- `/Volumes/projects/Epoxy/Leveler`
- `/Volumes/projects/CarltonCrafted`
- `~/.hermes/scripts/grok_tag.py`
- `~/data/consolidated-okf/bundle/`

_Importance: 6 · Confidence: 1_
