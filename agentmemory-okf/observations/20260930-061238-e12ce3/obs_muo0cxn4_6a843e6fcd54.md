---
type: Observation
title: Updated hermes-ui skill with desktop build/PATH and i18n workflow notes
description: skill_manage patch to the hermes-ui skill
resource: agentmemory://observation/obs_muo0cxn4_6a843e6fcd54
tags: ["node PATH configuration", "npm typecheck", "i18n key regeneration", "skill documentation", "Hermes repo Python environment", "observation"]
timestamp: 2026-09-30T11:14:31.885661+00:00
source: agentmemory
session_id: 20260930_061238_e12ce3
importance: 5
confidence: 1
---
# Summary

The hermes-ui skill was patched with desktop-environment specifics needed for building and testing the app: node tooling lives outside the default PATH, and i18n key regeneration must be committed alongside feature work. This prevents repeated rediscovery of setup details when working on Hermes UI tasks.

## Facts
- hermes-agent desktop has node_modules installed successfully, but the default PATH lacks node, so commands must be prefixed with export PATH="/Users/davec/.hermes/tools/node-26.7.0-darwin-arm64/bin:$PATH"
- Verification command: npm run typecheck in apps/desktop, which exits 0 with no output
- After adding i18n copy, run npm run i18n:keys to regenerate tracked locales/_keys.desktop.json, which should be included in the feature commit
- Note retained that the Hermes repo Python is NOT the system python3

## Concepts
- node PATH configuration
- npm typecheck
- i18n key regeneration
- skill documentation
- Hermes repo Python environment

## Files
- `apps/desktop`
- `locales/_keys.desktop.json`

_Importance: 5 · Confidence: 1_
