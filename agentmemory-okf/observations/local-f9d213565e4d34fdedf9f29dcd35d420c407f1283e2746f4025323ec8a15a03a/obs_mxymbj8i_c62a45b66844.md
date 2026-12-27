---
type: CommandRun
title: Explored Hermes config CLI and custom key settings
description: Ran shell commands to inspect hermes config help and custom key UI code
resource: agentmemory://observation/obs_mxymbj8i_c62a45b66844
tags: ["Hermes Agent configuration management", "custom key settings UI", "hermes config CLI subcommands", "commandrun"]
timestamp: 2026-12-22T11:26:06.882340+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

Investigated the Hermes Agent configuration system by checking the config CLI help and searching the desktop settings source for custom key functionality. Found that config supports subcommands like set/get/unset/check/migrate, and the settings UI has a CustomKeyAddForm component that calls addKey to register new custom keys. This establishes how users add and manage custom configuration keys in the Hermes desktop app.

## Facts
- Command completed successfully in 7660ms with no error
- `hermes config` subcommands: show, edit, get, set, unset, path, env-path, check, migrate
- `addKey(key: string)` function defined in env-credentials.tsx line 240
- `CustomKeyAddForm` component in keys-settings.tsx handles adding custom keys via addKey
- Custom key input ID: settings-custom-key-name; feedback ID: settings-custom-key-feedback
- Grep searched settings .tsx files and i18n/en.ts for add custom/customKey/addKey patterns

## Concepts
- Hermes Agent configuration management
- custom key settings UI
- hermes config CLI subcommands

## Files
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/app/settings/env-credentials.tsx`
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/app/settings/keys-settings.tsx`
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 5 · Confidence: 1_
