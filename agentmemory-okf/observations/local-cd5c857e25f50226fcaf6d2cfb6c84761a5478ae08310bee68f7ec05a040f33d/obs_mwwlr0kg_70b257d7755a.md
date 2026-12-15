---
type: file_edit
title: Update hermes-desktop knowledge base
description: Patching documentation/instructions for hermes-desktop
resource: agentmemory://observation/obs_mwwlr0kg_70b257d7755a
tags: ["git worktree", "vitest setup", "i18n localization workflow", "code generation", "prettier formatting", "file_edit"]
timestamp: 2026-11-25T20:54:54.880665+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

The documentation for hermes-desktop was updated to include critical troubleshooting steps for Vitest in worktrees, proper contract regeneration, and the specific automated workflow for handling i18n locale gaps.

## Facts
- Vitest fails in git worktrees due to missing '/vitest.setup.ts' module
- Workaround for Vitest: use a detached git worktree in ~/.hermes/cache/scratch/ and use Node 26
- Prettier reformatting might affect existing line offsets; use git diff --numstat to verify
- Regenerate gateway contracts using scripts/gen_gateway_contracts.py instead of Prettier
- Locale gap workflow: update types and locale files, then run OVERLAY_GAPS_UPDATE=1 pnpm exec vitest run src/i18n/overlay-completeness.test.ts
- Supported locales for gap updates include ar and zh-hant

## Concepts
- git worktree
- vitest setup
- i18n localization workflow
- code generation
- prettier formatting

## Files
- `scripts/gen_gateway_contracts.py`
- `src/i18n/overlay-completeness.test.ts`

_Importance: 5 · Confidence: 1_
