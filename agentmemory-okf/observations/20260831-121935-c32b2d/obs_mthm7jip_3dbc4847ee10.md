---
type: file_edit
title: Patched okf-agentmemory-index skill: tag/facet, AM facet API, import manifest
description: Added post-ingest tagging, facet API contract, and import manifest schema notes
resource: agentmemory://observation/obs_mthm7jip_3dbc4847ee10
tags: ["AM facet API", "import manifest", "Grok tagging", "OKF frontmatter", "file_edit"]
timestamp: 2026-08-31T19:12:06.286202+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 5
confidence: 1
---
# Summary

Extended the okf-agentmemory-index skill documentation after ingest work. Captured operational pitfalls: the AM facet POST silently no-ops without targetType despite HTTP 200, and the import manifest uses conversation_ids rather than imported_ids. Also documented the reusable grok_tag.py tagging step and where merge-phase details live.

## Facts
- Skill 'okf-agentmemory-index' SKILL.md patched successfully with one replacement.
- Added tag/facet step: ~/.hermes/scripts/grok_tag.py --dry-run | --apply classifies imported docs, appends bucket to OKF frontmatter tags, facet-tags AM memory with grok_bucket and project name.
- AM facet API: POST /agentmemory/facets requires targetType (memory/action/observation), targetId, dimension, value; missing targetType returns HTTP 200 with error body (silent no-op).
- Read-back via GET /agentmemory/facets?targetId; bulk via POST /agentmemory/facets/query with matchAll/matchAny; counts via facets/stats.
- Import manifest at ~/data/consolidated-okf/import-manifest.json uses imports[*].conversation_ids (not imported_ids); Grok exports are full history, adapters skip listed ids.
- Merge-phase detail documented in references/external-import-merge.md.

## Concepts
- AM facet API
- import manifest
- Grok tagging
- OKF frontmatter

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
