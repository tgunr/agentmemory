---
type: CommandRun
title: Explored OKF bundle structure and sample file
description: Listed ~/data/consolidated-okf/bundle and inspected first markdown file
resource: agentmemory://observation/obs_mtg0cr6w_0fa485cc118f
tags: ["OKF bundle", "Hermes conversation export", "Markdown YAML frontmatter", "session metadata", "commandrun"]
timestamp: 2026-08-30T16:12:31.781696+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect the OKF bundle directory structure and view a sample markdown file. The bundle contains 918 hermes__-prefixed .md files. A sample file revealed the OKF format: YAML frontmatter describing conversation metadata followed by Markdown content with user/assistant message turns, useful for understanding how conversation sessions are persisted.

## Facts
- Bundle directory at ~/data/consolidated-okf/bundle contains 918 entries
- Files are named with hermes__ prefix, e.g. hermes__20260610_152322_a6eb87.md
- Sample file uses YAML frontmatter with fields: type, title, description, resource, tags, timestamp, session_id, model, input_tokens, output_tokens, estimated_cost_usd
- Sample conversation titled "Apple FM Serve · Jul 23 17:24", session cron_2fb1c7a86634_20260723_172441, model kilo-auto/efficient, 8 messages
- Sample metadata: 8367 input tokens, 371 output tokens, estimated cost $0.0036
- OKF file format combines YAML header with Markdown body containing conversation turns

## Concepts
- OKF bundle
- Hermes conversation export
- Markdown YAML frontmatter
- session metadata

## Files
- `~/data/consolidated-okf/bundle`

_Importance: 5 · Confidence: 1_
