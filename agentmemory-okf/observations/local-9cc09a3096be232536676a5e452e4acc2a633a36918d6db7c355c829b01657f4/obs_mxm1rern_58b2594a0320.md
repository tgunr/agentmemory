---
type: CommandRun
title: skill_manage batch patch failed on references/atomm-catalog.md
description: Post-tool-call hook output showing patch old_string mismatch and batch rollback
resource: agentmemory://observation/obs_mxm1rern_58b2594a0320
tags: ["skill_manage batch patch", "old_string mismatch", "transaction rollback", "references/atomm-catalog.md", "commandrun"]
timestamp: 2026-12-13T16:17:21.539302+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

A skill_manage batch attempted two patches to references/atomm-catalog.md under the 'web-scraping' skill. The first patch failed because its old_string (`- \`type:"print"\`\n  returns error 10000; print-side params are unverified.`) did not exist verbatim in the file; the real text wraps it inside a longer line about type matching the catalog. Because the batch failed at index 0, all operations were rolled back and no file changes were made.

## Facts
- Tool: skill_manage, task_id: 10bcee23-e6f6-4331-a915-80cf1c4a7e6a
- Operation 0 (patch on 'web-scraping' in references/atomm-catalog.md) failed: old_string did not match file content
- File actually contains `\`type\` must match the catalog (\`laser\` for laser-projects). \`type:"print"\`` on line 43, not the isolated `\`type:"print"\`` expected
- Second patch operation was also part of the same batch but completed_before_failure: 0
- Batch aborted, all touched skills rolled back; no changes persisted
- Error suggests matching sections at lines 39-44 and 41-46 of the file preview

## Concepts
- skill_manage batch patch
- old_string mismatch
- transaction rollback
- references/atomm-catalog.md

## Files
- `references/atomm-catalog.md`

_Importance: 5 · Confidence: 1_
