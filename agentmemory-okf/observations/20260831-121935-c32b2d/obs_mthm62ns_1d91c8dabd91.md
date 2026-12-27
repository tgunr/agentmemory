---
type: Error
title: Patch to session-consolidation skill rejected: not curator-managed
description: Autonomous curation blocked on user-owned skill
resource: agentmemory://observation/obs_mthm62ns_1d91c8dabd91
tags: ["skill curator management", "import manifest schema", "Grok full-history export deduplication", "conversation_ids", "error"]
timestamp: 2026-08-31T19:10:57.780151+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 6
confidence: 1
---
# Summary

An autonomous curation attempt to patch the session-consolidation skill was rejected because the skill is user-owned (created_by=None) and not opted into curator management. The patch intended to correct the import manifest section, replacing an inaccurate schema (`{source, exported_file, sha256, imported_ids[], imported_at}`) with the actual on-disk schema using `conversation_ids` under `imports[*]`. The corrected documentation has not yet been applied.

## Facts
- Attempted to patch skill "session-consolidation" via skill_manage with action "patch"
- Patch failed: skill is not curator-managed (created_by=None); user-owned skills are off-limits to autonomous curation
- Suggested remediation: run `hermes curator adopt session-consolidation` to opt it in
- The attempted patch would have corrected the import manifest documentation to reflect the real on-disk schema
- Actual manifest schema: top-level `{ "<source>": { "note": ..., "imports": [ { "export_zip", "zip_sha256", "imported_at", "imported_by", "conversation_count", "conversation_ids", ... } ] } }`
- Adapters MUST skip ids in `imports[*].conversation_ids` and append a new entry per run; key is `conversation_ids`, not `imported_ids`
- Verified: re-running the Grok zip after import yields 0 new docs

## Concepts
- skill curator management
- import manifest schema
- Grok full-history export deduplication
- conversation_ids

_Importance: 6 · Confidence: 1_
