---
type: CommandRun
title: Curator patch rejected for user-owned classify skill
description: skill_manage patch action on 'classify' refused due to missing curator ownership
resource: agentmemory://observation/obs_mtf2ylr9_ab0016b9a550
tags: ["skill curation", "user-owned skills", "hermes curator adopt", "method_ctx.install NameError", "commandrun"]
timestamp: 2026-08-30T00:37:44.226277+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

The autonomous curator attempted to patch documentation for the 'classify' skill but was refused because the skill is user-owned rather than curator-managed. The patch would have added notes about fm_router being on-device and a desktop gateway NameError bug in method_ctx.install(). To allow future autonomous patches, the user must explicitly adopt the skill via `hermes curator adopt classify`.

## Facts
- skill_manage tool called with action "patch" on skill "classify"
- Patch failed: skill is not curator-managed (created_by=None); user-owned skills are off-limits to autonomous curation
- Suggested remediation: run `hermes curator adopt classify` to opt the skill in
- Rejected patch content documented fm_router as on-device and a desktop `/classify` NameError bug in `method_ctx.install()` located in `tui_gateway/methods_tools.py`
- Same gateway bug also breaks `/route` and `/optimize`; referenced in `hermes-desktop` skill and `references/quick-command-dispatch-debug.md`

## Concepts
- skill curation
- user-owned skills
- hermes curator adopt
- method_ctx.install NameError

## Files
- `tui_gateway/methods_tools.py`
- `references/quick-command-dispatch-debug.md`

_Importance: 5 · Confidence: 1_
