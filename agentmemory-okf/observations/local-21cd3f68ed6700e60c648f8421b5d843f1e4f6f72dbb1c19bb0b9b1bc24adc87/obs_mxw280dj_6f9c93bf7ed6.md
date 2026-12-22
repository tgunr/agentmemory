---
type: file_write
title: CLI collect subcommand test suite written
description: Python unittest module testing collect, JSON output, exit codes, and state persistence
resource: agentmemory://observation/obs_mxw280dj_6f9c93bf7ed6
tags: ["Python unittest", "CLI testing", "JSON output", "exit codes", "state persistence", "file_write"]
timestamp: 2026-12-20T16:27:57.799713+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

Test content for the `collect` CLI subcommand was written, covering JSON dry-run output, state and item persistence, source listing, and error exit codes. The tests exercise configuration parsing, duplicate detection on re-run, and validation failures, using a temporary directory and a mock local server.

## Facts
- Test module covers `collect` subcommand with dry-run JSON output, non-dry-run state writes, list sources, bad config exit code 2, and unknown source exit code 2
- Tests use `serve()` context manager for local server, write YAML config via `write_config`, and capture stdout/stderr via `run` helper
- Dry run test asserts exit code 0, `dry_run` true, 3 items, `rss` kind, and no output directory created
- Non-dry run test asserts state.json and items.jsonl are written, then re-run yields empty items with 3 duplicates
- Bad config test expects exit code 2 and "Invalid configuration" in stderr; unknown source test truncated but also expects exit code 2
- Tests are skipped if PyYAML is not installed

## Concepts
- Python unittest
- CLI testing
- JSON output
- exit codes
- state persistence

_Importance: 5 · Confidence: 1_
