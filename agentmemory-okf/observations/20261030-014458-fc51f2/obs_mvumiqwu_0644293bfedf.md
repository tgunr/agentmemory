---
type: Observation
title: Session Librarian skill: session organization workflow
description: Retrieved skill definition for managing the user's session library conversationally.
resource: agentmemory://observation/obs_mvumiqwu_0644293bfedf
tags: ["session library organization", "FTS5 full-text search", "Hermes sessions CLI", "session renaming and archiving", "destructive command dry-run", "backup export", "branch lineage", "observation"]
timestamp: 2026-10-30T07:01:14.042424+00:00
source: agentmemory
session_id: 20261030_014458_fc51f2
importance: 2
confidence: 1
---
# Summary

The agent retrieved the session-librarian skill, which defines a conversational workflow for finding, renaming, archiving, and pruning past sessions. The skill enforces planning before mutations and prefers reversible archival over destructive deletion. It is relevant to session organization and cleanup tasks.

## Facts
- Skill name is session-librarian, version 1.0.0, author Hermes Agent + Teknium, license MIT, platforms linux/macos/windows, category productivity, tags Sessions/Organization/Cleanup/Library/Productivity, related skill weekly-review-planning.
- Purpose: manage the session library by topic—find past sessions, summarize decisions, rename meaningfully, split work into parallel sessions, and propose stale sessions for archive or deletion; always shows a plan before touching anything.
- Two surfaces: session_search tool (FTS5 over the message store) for topic/content search; hermes sessions list / stats via terminal for metadata such as age, source, cost, tokens, and workspace.
- Operations: rename with hermes sessions rename session_id title; bulk soft-hide with hermes sessions archive filters (reversible); destructive delete/prune via hermes sessions delete or prune filters; export with hermes sessions export --session-id id --format md; fork work with /branch.
- Procedure: discover with session_search query limit 5-10, varying phrasing; summarize each session using bookend_start goal and bookend_end resolution; present a plan table before any mutation and wait for go-ahead, except a single explicitly dictated rename; prefer archive over delete; run destructive commands with --dry-run first and re-run with --yes after confirmation; offer export backup before deleting meaningful content.
- Reporting should cover renames applied, archived count plus undo via --include-archived, exports, and skipped items with reasons.
- Branch chains and ancestor summaries require reading the SQLite store directly, per references/branch-lineage.md.

## Concepts
- session library organization
- FTS5 full-text search
- Hermes sessions CLI
- session renaming and archiving
- destructive command dry-run
- backup export
- branch lineage

## Files
- `references/branch-lineage.md`

_Importance: 2 · Confidence: 1_
