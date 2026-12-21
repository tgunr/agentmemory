---
type: CommandRun
title: Inspected consolidated OKF bundle: 1053 conversation markdown files
description: Checked directory listing, file count, and YAML frontmatter of a sample session file
resource: agentmemory://observation/obs_mthhjgdn_465d676b915b
tags: ["OKF bundle", "markdown YAML frontmatter", "conversation archive", "Hermes sessions", "token and cost metadata", "commandrun"]
timestamp: 2026-08-31T17:01:24.007723+00:00
source: agentmemory
session_id: 20260831_113639_4c9b39
importance: 3
confidence: 1
---
# Summary

Verified that the consolidated OKF memory bundle is populated and consistently structured as per-session conversation markdown with YAML frontmatter and token/cost metadata. This establishes the bundle as a searchable corpus of past agent/chat sessions that could be indexed or retrieved from.

## Facts
- Bundle directory is ~/data/consolidated-okf/bundle/ and contains 1053 markdown files, all named with a hermes__ prefix (e.g. hermes__01ee7c61f99f.md, hermes__10a0df62-9b4c-4c28-b384-5b13c7be2331.md, hermes__20260610_152322_a6eb87.md).
- Sample file hermes__01ee7c61f99f.md frontmatter: type: Conversation, title: 01ee7c61f99f, description: "Hermes session: 84 messages", resource: "hermes://session/01ee7c61f99f", tags: ["conversation","hermes","webui"], timestamp: "2026-07-31T00:47:20Z", session_id: 01ee7c61f99f, model: "tencent/hy3:free", input_tokens: 113290, output_tokens: 35658, estimated_cost_usd: 0.0.
- File body structure: a "# Conversation" heading, metadata bullets (Session ID, Source webui, Model, Started, Messages, Tokens), then per-message sections formatted like "### 👤 User — 2026-07-31T00:47:20Z".
- Command exited with code 0 and no errors; listing and frontmatter extraction both succeeded.

## Concepts
- OKF bundle
- markdown YAML frontmatter
- conversation archive
- Hermes sessions
- token and cost metadata

## Files
- `~/data/consolidated-okf/bundle/`
- `~/data/consolidated-okf/bundle/hermes__01ee7c61f99f.md`

_Importance: 3 · Confidence: 1_
