---
type: file_edit
title: Patched project-new skill documentation
description: skill_manage tool updated autonomous-ai-agents/project-new skill
resource: agentmemory://observation/obs_mxvzvbez_03bf64ac78ad
tags: ["skill management", "hermes skills", "project registration", "sqlite database operations", "lint warnings", "file_edit"]
timestamp: 2026-12-20T15:22:06.347549+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched the autonomous-ai-agents/project-new skill to clarify database write behavior, registration vs scaffolding, and parent_id handling for nested projects. The patch succeeded with one advisory lint warning about shell utility reference. This matters for accurate project creation workflows in the Hermes system.

## Facts
- Tool: skill_manage, action: patch, skill name: autonomous-ai-agents/project-new
- Operations applied: 1, duration: 150ms, status: ok, success: true
- Added documentation: desktop_project create writes to PROFILE DB (~/.hermes/profiles/<profile>/projects.db), not canonical ~/.hermes/projects.db
- Added documentation: verify row exists in canonical DB after create with SELECT WHERE slug='<slug>'; INSERT if missing
- Added documentation: existing checkouts use lowercase on-disk folder name over given name
- Added documentation: nested projects need manual parent_id since desktop_project create does not set it
- Lint warning: shell-utility-reference - prose references `ls`; use search_files(target='files') instead
- Tool call ID: toolu_bdrk_017pwqiz6xs3VZs4dhAzdApC

## Concepts
- skill management
- hermes skills
- project registration
- sqlite database operations
- lint warnings

## Files
- `autonomous-ai-agents/project-new`

_Importance: 5 · Confidence: 1_
