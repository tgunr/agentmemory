---
type: CommandRun
title: Discovered i18n:keys npm script in desktop app
description: Listed i18n-related scripts from package.json
resource: agentmemory://observation/obs_muo860x9_cba0e2c9bd8c
tags: ["npm scripts", "i18n", "internationalization keys", "commandrun"]
timestamp: 2026-09-30T14:53:06.473153+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

The agent executed a Node.js one-liner to filter npm scripts containing "i18n" from package.json in the desktop app directory. It discovered the i18n:keys script which runs scripts/i18n-keys.mjs, revealing how internationalization keys are handled in this project.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop
- Found script: i18n:keys = node scripts/i18n-keys.mjs
- Exit code 0, no error

## Concepts
- npm scripts
- i18n
- internationalization keys

## Files
- `~/.hermes/hermes-agent/apps/desktop/package.json`
- `~/.hermes/hermes-agent/apps/desktop/scripts/i18n-keys.mjs`

_Importance: 3 · Confidence: 1_
