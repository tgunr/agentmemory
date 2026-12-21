---
type: file_edit
title: Add --review-file arg and harden /tmp path check in renderer script
description: Patch to /tmp/hermes-verify-panel-audit/renderer-tagged.py main()
resource: agentmemory://observation/obs_mx9irh0z_e500f420125a
tags: ["argparse CLI options", "path validation", "Path.is_relative_to confinement check", "findmnt mount verification", "test override safety guard", "Python patch tool", "file_edit"]
timestamp: 2026-12-04T21:52:17.651087+00:00
source: agentmemory
session_id: 20261204_154937_0baf33
importance: 5
confidence: 1
---
# Summary

Added a configurable --review-file argument for the private cut-review JSON and made REPORT_FILE a resolved global path. The --test-no-mount-check guard was hardened to use resolved Path.is_relative_to semantics and to validate all three paths (SRC, CACHE, REVIEW_FILE) are confined to /tmp, preventing prefix-spoofing like /tmpfoo.

## Facts
- global declaration extended to include REVIEW_FILE (global SRC, CACHE, THUMBS, REVIEW_FILE)
- New CLI arg: --review-file (type=Path, default=REVIEW_FILE, help="private cut-review JSON")
- REVIEW_FILE is set from args.review_file.absolute() alongside SRC and CACHE
- Mount-check guard replaced string prefix test with Path.is_relative_to(tmp) using resolved Path('/tmp')
- Guard now rejects any of SRC, CACHE, REVIEW_FILE that is not under /tmp or equals /tmp itself
- Non-test path still derives mount via findmnt -n -o TARGET -T and requires mount == '/beta/design'
- Lint status ok; patch succeeded on /private/tmp/hermes-verify-panel-audit/renderer-tagged.py

## Concepts
- argparse CLI options
- path validation
- Path.is_relative_to confinement check
- findmnt mount verification
- test override safety guard
- Python patch tool

## Files
- `/tmp/hermes-verify-panel-audit/renderer-tagged.py`
- `/private/tmp/hermes-verify-panel-audit/renderer-tagged.py`

_Importance: 5 · Confidence: 1_
