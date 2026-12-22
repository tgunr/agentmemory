---
type: subagent
title: session-consolidation skill content retrieved
description: Viewing skill definition for importing AI chat exports into OKF+AM
resource: agentmemory://observation/obs_mti6gzv5_db432df6f983
tags: ["session consolidation", "AI chat history import", "OKF markdown", "AgentMemory index", "import manifest", "idempotent re-import", "subagent"]
timestamp: 2026-09-01T04:39:19.694674+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 7
confidence: 1
---
# Summary

The session-consolidation skill was viewed, revealing a proven pipeline for importing external AI chat histories into the local OKF+AM knowledge stack. The process uses platform-specific adapters to convert exports to OKF markdown, an idempotent indexer to ingest into AgentMemory, a title-first tagger for frontmatter tags and AM facets, and an import manifest to prevent duplicate imports from full-history re-exports. Verified with Grok (121 conversations); re-running the Grok zip after import yields 0 new docs.

## Facts
- Skill name: session-consolidation; description: Import Grok/ChatGPT/Claude/Abacus exports into OKF+AM
- Architecture proven 2026-08-31 with Grok, 121 conversations
- OKF bundle: ~/data/consolidated-okf/bundle/ with files named <source>__<session_id>.md
- Indexer: ~/.hermes/scripts/okf_to_agentmemory.py — idempotent, skips existing docs; KNOWN_SOURCES patched per platform prefix
- Import manifest: ~/data/consolidated-okf/import-manifest.json — guards full-history re-exports; records {source, exported_file, sha256, imported_ids[], imported_at}
- Adapter: ~/.hermes/scripts/grok_to_okf.py; Tagger: ~/.hermes/scripts/grok_tag.py with --dry-run first
- Grok specifics: id field is _id not id; timestamps are Mongo epoch ms; response.message can be dict or plain string; workspace_id=None (projects are image-tool shells)
- AM API on localhost:3111 with Bearer from ~/.agentmemory/.env AGENTMEMORY_SECRET; POST /agentmemory/facets requires targetType: "memory" and resp["success"] must be checked (HTTP 200 can still be an error)
- Pipeline: inspect export → adapter to OKF → index → classify/tag → project merge → archive → verify → record
- Project copies are read-only browsing copies; canonical copies live in the bundle; verify target paths exist before copying (registry paths may be dead)

## Concepts
- session consolidation
- AI chat history import
- OKF markdown
- AgentMemory index
- import manifest
- idempotent re-import

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.hermes/scripts/am.py`
- `~/data/consolidated-okf/import-manifest.json`
- `~/.hermes/scripts/grok_to_okf.py`
- `~/.hermes/scripts/grok_tag.py`
- `~/.hermes/plans/session-consolidation-plan.md`
- `~/data/consolidated-okf/bundle/`

_Importance: 7 · Confidence: 1_
