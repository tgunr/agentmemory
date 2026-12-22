---
type: CommandRun
title: Located writeJson usage and definition in Hermes desktop app
description: grep search across store layer and lib/storage.ts
resource: agentmemory://observation/obs_mtye4cmq_3bf8b702ea77
tags: ["writeJson", "persistencia de almacenamiento", "storage abstraction layer", "commandrun"]
timestamp: 2026-09-12T12:57:45.454548+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A terminal grep was run to find all writeJson usages in the Hermes desktop app store layer and to locate its definition. The results show writeJson is a shared storage persistence function imported from @/lib/storage and called across multiple store modules to persist tiles, session states, BOT chat scope, and session owner hints. Its definition lives in ./lib/storage.ts:76 with signature (key: string, value: unknown).

## Facts
- writeJson is imported from '@/lib/storage' in ./store/route-tiles.ts, ./store/session-states.ts, ./store/session.ts, and ./store/translucency.ts
- writeJson call sites include ./store/route-tiles.ts:35, ./store/session-states.ts:871/900/1145, ./store/session.ts:908/1053
- writeJson is defined at ./lib/storage.ts:76 as: export function writeJson(key: string, value: unknown)
- grep command searched *.ts and *.tsx under ./store/*.ts then searched entire repo for function definition

## Concepts
- writeJson
- persistencia de almacenamiento
- storage abstraction layer

## Files
- `./store/route-tiles.ts`
- `./store/session-states.ts`
- `./store/session.ts`
- `./store/translucency.ts`
- `./lib/storage.ts`

_Importance: 5 · Confidence: 1_
