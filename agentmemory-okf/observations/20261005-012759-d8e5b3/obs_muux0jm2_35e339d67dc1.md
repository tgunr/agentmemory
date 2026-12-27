---
type: CommandRun
title: Dry-run hermes session archive for dead-model and tiny cron runs
description: Two filters tested; no sessions archived
resource: agentmemory://observation/obs_muux0jm2_35e339d67dc1
tags: ["hermes sessions archive", "session cleanup", "dry-run", "commandrun"]
timestamp: 2026-10-05T07:15:18.214918+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

Ran two dry-run invocations of `hermes sessions archive` to preview cleanup of low-value sessions: dead-model residue from Qwen3.8-27B-tq4-g64 and tiny cron runs from Qwen3.5-0.8B-BF16. Each surfaced 7 candidate sessions of 2 messages; no changes were made.

## Facts
- First filter: model Qwen3.8-27B-tq4-g64, max 2 messages, dry run — 7 candidate sessions listed (kanban source), all 2 msgs, topics "Preprocess images and convert format" and "Implement PNG, SVG, and DXF classification"
- Second filter: source cron, max 2 messages, dry run — 7 candidate sessions listed, model Qwen3.5-0.8B-BF16, topics "Important-mail monitor" (2) and "hermes-conversations-okf-mirror" (5)
- Both runs reported "Dry run — nothing archived." and exited 0

## Concepts
- hermes sessions archive
- session cleanup
- dry-run

_Importance: 4 · Confidence: 1_
