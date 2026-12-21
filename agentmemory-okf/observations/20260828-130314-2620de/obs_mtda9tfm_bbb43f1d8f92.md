---
type: FileRead
title: Read SKILL.md for projects-use-workflow
description: Lines 95-106 of 182 in a workflow skill documentation file
resource: agentmemory://observation/obs_mtda9tfm_bbb43f1d8f92
tags: ["CLI argument parser", "sqlite3 session management", "workflow skill documentation", "プロジェクト使用ワークフロー", "fileread"]
timestamp: 2026-08-28T18:26:52.346203+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 3
confidence: 1
---
# Summary

Read a section of the projects-use-workflow SKILL.md file covering the implementation of a "use" CLI command, including session CWD management via sqlite3, argument parser setup, and documentation requirements. The file was truncated at line 106 of 182.

## Facts
- File path: /Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md
- File size: 8697 bytes, total lines: 182, truncated: true
- Lines 95-106 describe _set_session_cwd(session_id, path), cmd_use(args, data), a parser line in build_parser() for the "use" subcommand, and one docstring line
- The "use" subcommand accepts positional "name" plus --session, --note, and --no-cd flags, setting func=cmd_use
- Read hint: use offset=107 to continue reading

## Concepts
- CLI argument parser
- sqlite3 session management
- workflow skill documentation
- プロジェクト使用ワークフロー

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects-use-workflow/SKILL.md`

_Importance: 3 · Confidence: 1_
