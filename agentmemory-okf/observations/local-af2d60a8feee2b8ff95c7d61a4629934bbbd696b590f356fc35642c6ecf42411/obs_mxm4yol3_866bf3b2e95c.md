---
type: CommandRun
title: Read overlay-gaps i18n coverage lines 30-60
description: Inspected desktop overlay translation gap mappings in overlay-gaps.json
resource: agentmemory://observation/obs_mxm4yol3_866bf3b2e95c
tags: ["i18n", "JSON locale catalog", "translation coverage gaps", "desktop app localization", "commandrun"]
timestamp: 2026-12-13T17:46:59.703185+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 2
confidence: 1
---
# Summary

A post-tool observation captured a read-only inspection of the desktop app's overlay i18n gap catalog. The output shows which locales are associated with selected message keys, with coverage varying across Arabic, German, Spanish, French, Japanese, Russian, Chinese simplified, and Chinese traditional. This is useful for tracking and prioritizing localization coverage work.

## Facts
- Terminal command ran sed -n '30,60p' on /Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/overlay-gaps.json and exited 0.
- The JSON maps message keys to arrays of language codes for overlay translation gaps; listed locales include ar, de, es, fr, ja, ru, zh, and zh-hant.
- assistant.catalogInstall.serverNotConnected is listed for ar, de, es, fr, ja, ru, zh, and zh-hant.
- assistant.clarify.noAnswer, assistant.clarify.notDelivered, and assistant.clarify.skipped are listed for ar only.
- assistant.mcpSetup keys authorizeAction, authorizeTitle, authorized, enableAction, enableTitle, enabled, envRequired, failed, gatewayDisconnected, installAction, installTitle, installed, reloadFailed, sendFailed, and toolCount are listed for ar, ja, and zh-hant.
- assistant.thread.errorAuthKinds.api_key.body, assistant.thread.errorAuthKinds.api_key.title, and assistant.thread.errorAuthKinds.oauth.title are listed for ru only.
- assistant.thread.errorChooseModel is listed for ar, ja, ru, zh, and zh-hant.
- assistant.thread.errorCodes.SESSION_NOT_OWNED.body and assistant.thread.errorCodes.SESSION_NOT_OWNED.title are listed for ru only; assistant.thread.errorCodes.auth.body and assistant.thread.errorCodes.auth.title are also listed for ru only.
- assistant.thread.errorCodes.SESSION_OWNER_BUSY.body, assistant.thread.errorCodes.SESSION_OWNER_BUSY.title, assistant.thread.errorCodes.SESSION_OWNER_UNCONFIRMED.body, and assistant.thread.errorCodes.SESSION_OWNER_UNCONFIRMED.title are listed for ar, de, es, fr, ja, ru, zh, and zh-hant.

## Concepts
- i18n
- JSON locale catalog
- translation coverage gaps
- desktop app localization

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/overlay-gaps.json`

_Importance: 2 · Confidence: 1_
