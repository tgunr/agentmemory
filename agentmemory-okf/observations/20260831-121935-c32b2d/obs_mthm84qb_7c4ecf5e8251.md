---
type: file_write
title: Created external-import-merge.md reference doc in okf-agentmemory-index skill
description: Documents the post-ingest merge phase proven by the Grok merge (121 convs, 2026-08-31)
resource: agentmemory://observation/obs_mthm84qb_7c4ecf5e8251
tags: ["external import merge", "bucket classification", "project merge", "archive layout", "OKF frontmatter", "agentmemory REST API", "file_write"]
timestamp: 2026-08-31T19:12:33.776843+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 7
confidence: 1
---
# Summary

A new reference document was added to the okf-agentmemory-index skill capturing the full post-ingest merge phase, proven on the Grok merge of 121 conversations. It covers title-first bucket classification, checking all profile DBs before creating projects, dead-path handling, project merge layout, archive structure with lossless orphaned media, Desktop project registration, five verification pitfalls (variable-length frontmatter tags, manifest keys, search response shape, facet endpoints, heredoc blocklist), and record-keeping steps.

## Facts
- File written to /Users/davec/.hermes/skills/software-development/okf-agentmemory-index/references/external-import-merge.md
- Bucket classification must keyword-match the conversation TITLE first; body-text matching over-captures because assistant replies mention "model/Grok/skill/API"
- Grok final buckets: cooking 12, leveler 9, carltoncrafted 5, ai-dev 17, ranch 9-10, autos 7, audio 6, chatter 13, misc 31, plus small ones
- Project merge requires scanning ALL project DBs (root ~/.hermes/projects.db and per-profile ~/.hermes/profiles/<name>/projects.db) before creating any new project
- cooking bucket merged into existing 'recipies' project at ~/Documents/Recipes rather than creating a near-duplicate
- Registry paths can be dead (Leveler pointed at Epoxy/Leveler but real folder was Epoxy/projects/self-leveling-bed); always ls target before copying and fix DB row if dead, backing up DB first
- Merge layout per project: <project>/grok-knowledge/ (or <source>-knowledge/) with docs copied plus INDEX.md; header notes canonical copies live in OKF bundle
- Archive remainder goes to ~/data/<platform>-archive/ with one subfolder per bucket, README.md (bucket table + counts, export stats, date), and assets/ with manifest.csv (uuid, ext, status matched/orphaned, original_prompt, link)
- Keep orphaned media (lossless); Grok had 72 of 89 media_posts with no file including all 23 videos
- Archive registered as Desktop project (<platform>_archive / grok_archive) anchored at archive dir
- Verification pitfalls: OKF frontmatter tags variable length (3 vs 4 slots with project:<name>); import-manifest keys are imports[*].conversation_ids; AM POST /search id may be absent; facet endpoints and bulk counts; hardline blocklist rejects big inline heredocs so write_file to /tmp first
- Record-keeping: flip plan file status (proposed to EXECUTED) and append platform status to consolidation skill/plan

## Concepts
- external import merge
- bucket classification
- project merge
- archive layout
- OKF frontmatter
- agentmemory REST API

## Files
- `references/external-import-merge.md`

_Importance: 7 · Confidence: 1_
