---
type: CommandRun
title: Located localSetup i18n keys and recent desktop commits
description: Searched desktop app i18n sources and reviewed git history for src/i18n/en.ts
resource: agentmemory://observation/obs_mv2ql3xf_989cba9a1afd
tags: ["i18n localization", "TypeScript type definitions", "local-setup offer store", "desktop app UI", "commandrun"]
timestamp: 2026-10-10T18:37:29.760396+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

A grep found the localSetup localization key spread across many locale model-menu and chrome files, with matching TypeScript types and a consumer in the desktop shell. The git log shows recent desktop work around updates, composer copy, onboarding, import sorting, and per-locale sidebar copy. This establishes where local setup UI copy and types are defined for further changes.

## Facts
- localSetup appears in model-menu locale files including es_model_menu.ts:16, de_model_menu.ts:16, ja_model_menu.ts:16, en.ts:3562, ru_model_menu.ts:16, fr_model_menu.ts:16, zh_model_menu.ts:16, and en_model_menu.ts:18.
- chrome locales also define localSetup at ar_chrome.ts:366 and zh-hant_chrome.ts:266.
- TypeScript i18n type definitions specify localSetup at types.ts:3050 and types_model_menu.ts:15.
- src/app/shell/local-setup-menu-row.tsx imports $localSetupRowFit and refreshLocalSetupEligibility from @/store/local-setup-offer, then uses useStore and useI18n().t.shell.modelMenu.localSetup.
- Recent git history includes 9287719a65 about updates for stable releases or every commit for source installs, 24051d9084 dropping a composer strip, 3adc457de5 merging origin/main into sid/onboarding, 354724fb08 sorting projects-sibling imports, and bf8cf34c50 moving sidebar projects copy into per-locale files for issue 73091.

## Concepts
- i18n localization
- TypeScript type definitions
- local-setup offer store
- desktop app UI

## Files
- `src/i18n/en.ts`
- `src/i18n/en_model_menu.ts`
- `src/i18n/types.ts`
- `src/i18n/types_model_menu.ts`
- `src/app/shell/local-setup-menu-row.tsx`

_Importance: 4 · Confidence: 1_
