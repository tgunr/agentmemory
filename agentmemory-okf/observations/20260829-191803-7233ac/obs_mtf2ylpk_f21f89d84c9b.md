---
type: file_edit
title: Patched hermes-desktop SKILL.md to reference dispatch debug doc
description: Added pointer to references/quick-command-dispatch-debug.md in skill documentation
resource: agentmemory://observation/obs_mtf2ylpk_f21f89d84c9b
tags: ["skill documentation patch", "hermes-desktop skill", "command.dispatch NameError", "method_ctx.install()", "editable install fix", "live-handler verification", "file_edit"]
timestamp: 2026-08-30T00:37:44.164560+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

The hermes-desktop skill's SKILL.md was patched so its index of supporting files now points to references/quick-command-dispatch-debug.md alongside scripts/probe_gateway.py. This makes the debugging notes for the desktop command.dispatch / method_ctx.install() NameError bug (editable-install fix and live-handler verification) discoverable from the main skill doc.

## Facts
- Action: skill_manage patch on skill 'hermes-desktop'; result success, 1 replacement in SKILL.md
- Patched the sentence "and `scripts/probe_gateway.py` for the gateway probe." to also mention `references/quick-command-dispatch-debug.md`
- The new reference covers the desktop `command.dispatch` / `method_ctx.install()` NameError class of bug
- That reference documents an editable-install fix plus live-handler verification
- Existing skill assets referenced: `scripts/probe_gateway.py` for the gateway probe

## Concepts
- skill documentation patch
- hermes-desktop skill
- command.dispatch NameError
- method_ctx.install()
- editable install fix
- live-handler verification

## Files
- `SKILL.md`
- `scripts/probe_gateway.py`
- `references/quick-command-dispatch-debug.md`

_Importance: 4 · Confidence: 1_
