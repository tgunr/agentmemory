---
type: CommandRun
title: Inspected project JSON docs and conversations structure
description: Python script scanning /Users/davec/Downloads/projects/*.json and conversations.json
resource: agentmemory://observation/obs_mti5u1jv_f2fe98fa60de
tags: ["JSON project metadata inspection", "document linkage analysis", "commandrun"]
timestamp: 2026-09-01T04:21:28.791725+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 4
confidence: 1
---
# Summary

A Python script scanned project JSON files to check for docs and prompt_template linkage, then inspected conversations.json structure. Results show most projects have zero docs and empty templates, while conversations carry an account uuid but no obvious project id linkage at the top level.

## Facts
- 8 project JSON files examined; names include X50, Vectric, Wood, Shapr3D, BuildBotics, Recipes, MCP, unsub-mail, Not, gCodeGen, How to use Claude
- Only unsub-mail (4 docs) and How to use Claude (2 docs) have non-empty docs arrays
- Doc keys are: content, created_at, filename, uuid
- conversations.json top-level keys: account, chat_messages, created_at, name, summary, updated_at, uuid
- account field contains a nested object with uuid: f08f8644-8772-4c1a-a7d5-4e42e9013307

## Concepts
- JSON project metadata inspection
- document linkage analysis

## Files
- `/Users/davec/Downloads/projects/*.json`
- `/Users/davec/Downloads/conversations.json`

_Importance: 4 · Confidence: 1_
