---
type: CommandRun
title: nanostores computed store usage in Hermes desktop app
description: grep found 8 computed([ derivations across store modules; nanostores v1.4.2 confirmed
resource: agentmemory://observation/obs_muo2p80p_e7c022fb7f43
tags: ["nanostores", "computed stores", "reactive state management", "tiendas computadas", "commandrun"]
timestamp: 2026-09-30T12:20:04.438478+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

A terminal command searched the Hermes desktop app's store and app source for nanostores computed() store derivations and checked the installed nanostores version. It found 8 computed store declarations across active-work, session-states, translucency, tips, prompts, and keybinds modules, confirming the app relies heavily on derived reactive state with nanostores v1.4.2.

## Facts
- Working directory: ~/.hermes/hermes-agent/apps/desktop
- src/store/active-work.ts:18 defines $activeWork = computed([$workingSessionIds, $sessions], ...)
- src/store/session-states.ts:1225 defines $draftSessionIds; line 3003 defines $focusedStoredSessionId; line 3030 defines $focusedSessionState
- src/store/translucency.ts:118 defines $translucency = computed([$translucencyBook, $appearance], ...)
- src/store/tips.ts:133 defines $spentTipCount = computed([$retiredTips, $tipShownAt], ...)
- src/store/prompts.ts:49 defines $active computed inside an object
- src/store/keybinds.ts:99 defines $comboIndex = computed([$bindings, $registryVersion], ...)
- nanostores package version is 1.4.2

## Concepts
- nanostores
- computed stores
- reactive state management
- tiendas computadas

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/active-work.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/session-states.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/translucency.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/tips.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/prompts.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/store/keybinds.ts`

_Importance: 5 · Confidence: 1_
