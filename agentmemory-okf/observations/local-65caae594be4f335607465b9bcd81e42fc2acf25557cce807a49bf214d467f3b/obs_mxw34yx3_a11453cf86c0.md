---
type: file_edit
title: README.md project structure table updated with new components
description: Updated README to reflect expanded CLI subcommands and new collector/runner/scheduler modules
resource: agentmemory://observation/obs_mxw34yx3_a11453cf86c0
tags: ["README documentation update", "project structure documentation", "collector modules", "launchd scheduling", "file_edit"]
timestamp: 2026-12-20T16:53:35.559072+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 4
confidence: 1
---
# Summary

The README project structure table was updated to document newly added modules including Reddit and Web/RSS collectors, the daily runner, scheduler plist, and install script. The CLI subcommands description was expanded to reflect run/collect/classify, and the tests description was broadened to cover the new test areas.

## Facts
- README.md at /home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/README.md was patched successfully
- cli.py description updated from "classify subcommand" to "run / collect / classify subcommands + backwards-compatible config validation"
- Added reddit.py entry: Reddit collector with JSON listings, time/keyword filters, backoff, dedupe state (docs/REDDIT.md)
- Added web.py entry: Web/RSS collector with feed + readable-HTML extraction, canonical-URL dedupe (docs/COLLECTORS.md)
- Added runner.py entry: Daily orchestration, cross-run dedupe, Markdown/JSON/CSV reports, retention (docs/RUNNER.md)
- Added scheduler/ entry: launchd plist template for daily job
- Added scripts/install-launchd.sh entry: Installs/removes LaunchAgent (macOS)
- tests/ description updated to mention collectors, scoring, classifier, pipeline, prompts and runner

## Concepts
- README documentation update
- project structure documentation
- collector modules
- launchd scheduling

## Files
- `/home/davec/.hermes/kanban/workspaces/t_8742a3cd/base/README.md`

_Importance: 4 · Confidence: 1_
