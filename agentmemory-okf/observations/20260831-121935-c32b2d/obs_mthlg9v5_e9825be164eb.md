---
type: file_write
title: Created grok_tag.py to classify and tag imported Grok OKF docs
description: Script written to /Users/davec/.hermes/scripts/grok_tag.py, verified with lint ok
resource: agentmemory://observation/obs_mthlg9v5_e9825be164eb
tags: ["OKF frontmatter tagging", "AgentMemory facet tags", "Grok conversation import classification", "regex-based document bucketing", "dry-run and apply CLI pattern", "indexer content hash avoidance", "file_write"]
timestamp: 2026-08-31T18:50:54.055970+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 7
confidence: 1
---
# Summary

A reusable Grok import tagging utility was created to route OKF documents into buckets, update frontmatter metadata, and synchronize facet tags with AgentMemory. The design separates title-based classification from a body rescue pass and keeps tag edits hash-neutral to prevent indexer churn. It provides dry-run and apply modes for safe rollout.

## Facts
- Created /Users/davec/.hermes/scripts/grok_tag.py (8751 bytes) with lint status ok and verified true.
- Script classifies imported Grok OKF documents into buckets, updates OKF frontmatter tags, and facet-tags matching AgentMemory memories.
- Configuration: BUNDLE is ~/data/consolidated-okf/bundle; AM_URL is http://localhost:3111.
- Merge bucket mapping: leveler -> Leveler root profile, carltoncrafted -> CarltonCrafted root profile, cooking -> recipies personal profile at /Users/davec/Documents/Recipes; all other buckets go to grok_archive with bucketed subfolders.
- CLI supports --dry-run to print the mapping table without writes and --apply to rewrite frontmatter plus facet-tag AgentMemory.
- Frontmatter tags use a format like tags: [conversation, <source>, <bucket>, project:<slug>]; tag-only edits avoid changing the indexer's content hash and thus avoid re-index churn.
- Classification uses title regex rules plus TRIVIAL_TITLES and short-title handling for chatter, a body-text rescue pass for misc docs, and buckets including audio, leveler, carltoncrafted, shop, ai-dev, aviation, cooking, ranch, pets, history-trivia, autos, finance, misc.

## Concepts
- OKF frontmatter tagging
- AgentMemory facet tags
- Grok conversation import classification
- regex-based document bucketing
- dry-run and apply CLI pattern
- indexer content hash avoidance

## Files
- `/Users/davec/.hermes/scripts/grok_tag.py`
- `/Users/davec/.hermes/../data/consolidated-okf/bundle`
- `/Users/davec/Documents/Recipes`

_Importance: 7 · Confidence: 1_
