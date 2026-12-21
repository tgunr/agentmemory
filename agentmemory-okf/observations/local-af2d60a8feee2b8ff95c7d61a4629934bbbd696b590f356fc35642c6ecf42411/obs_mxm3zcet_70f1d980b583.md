---
type: CommandRun
title: git show commit 97b7187a78 stat output
description: Inspected commit 97b7187a78cca16fca663b68bff220b65de6116c by Dave Carlton
resource: agentmemory://observation/obs_mxm3zcet_70f1d980b583
tags: ["git commit inspection", "lint fixes", "desktop i18n index", "repository labels", "commandrun"]
timestamp: 2026-12-13T17:19:30.965227+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 3
confidence: 1
---
# Summary

A terminal command ran `git show 97b7187a78 --stat` to inspect commit 97b7187a78, which landed stashed lint and desktop i18n index fixes across five files. The changes cover import probe error handling, a stale noqa removal, i18n key registration for Projects archive/statusbar, and test helper updates to read repo labels from projects.db. The command exited successfully with no errors.

## Facts
- Commit 97b7187a78cca16fca663b68bff220b65de6116c dated Sun Nov 15 07:35:35 2026 -0600
- Commit message: "chore: land stashed lint and desktop i18n index fixes"
- gateway/run.py and hermes_cli/kanban_db_dispatch.py: pass check=False on hermes_cli import probes; returncode is inspected, never raised
- gateway/session_controls.py: drop stale noqa on the resolver refusal
- locales/_keys.desktop.json: register Projects archive/statusbar keys so committed index matches en.ts
- tests/tui_gateway/test_projects_rpc.py: read cached repo labels straight off projects.db instead of ambient profile's slice
- 5 files changed, 17 insertions(+), 5 deletions(-)

## Concepts
- git commit inspection
- lint fixes
- desktop i18n index
- repository labels

## Files
- `gateway/run.py`
- `gateway/session_controls.py`
- `hermes_cli/kanban_db_dispatch.py`
- `locales/_keys.desktop.json`
- `tests/tui_gateway/test_projects_rpc.py`

_Importance: 3 · Confidence: 1_
