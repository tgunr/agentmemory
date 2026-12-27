---
type: CommandRun
title: Verify chip wrapper and ConnectionSwitcher in Hermes app asar
description: npx asar extract of /Applications/Hermes.app asar and grep for wrapper, Gateway label, switcher
resource: agentmemory://observation/obs_mtd9tgl4_a962aaac3cab
tags: ["asar archive extraction", "ConnectionSwitcher", "chip wrapper", "Hermes app", "commandrun"]
timestamp: 2026-08-28T18:14:09.205427+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to extract the Hermes.app asar archive and grep its JS assets for three markers: ui-stroke-tertiary (chip wrapper), Gateway: label, and ConnectionSwitcher. All three were found, confirming the wrapper and connection switcher code are bundled in the production asar.

## Facts
- Extracted /Applications/Hermes.app/Contents/Resources/app.asar to /tmp/asarca
- ui-stroke-tertiary found in /tmp/asarca/dist/assets/artifacts-F5LjxIzx.js — chip wrapper present
- Gateway: found in /tmp/asarca/dist/assets/connections-CsCHCY-W.js — Gateway label present
- ConnectionSwitcher found in asar assets — switcher present
- Exit code 0

## Concepts
- asar archive extraction
- ConnectionSwitcher
- chip wrapper
- Hermes app

## Files
- `/Applications/Hermes.app/Contents/Resources/app.asar`
- `/tmp/asarca/dist/assets/artifacts-F5LjxIzx.js`
- `/tmp/asarca/dist/assets/connections-CsCHCY-W.js`

_Importance: 4 · Confidence: 1_
