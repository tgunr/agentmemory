---
type: CommandRun
title: DRY run context7 enablement for develop profile
description: Hermes config modification via apply_classify.py
resource: agentmemory://observation/obs_mtf3hkvm_21ad856206eb
tags: ["Hermes profile configuration", "context7 enablement", "dry-run config changes", "commandrun"]
timestamp: 2026-08-30T00:52:29.550903+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

Ran the Hermes classification script in dry-run mode against the develop profile to enable context7 while disabling agentmemory, redmine, and Homebrew. The script reported the planned config.yaml changes but did not write them; --apply is required to persist.

## Facts
- Command set HERMES_HOME=/Users/davec/.hermes/profiles/develop and ran apply_classify.py --enable context7 --dry-run
- Target config path: /Users/davec/.hermes/profiles/develop/config.yaml
- Planned changes: agentmemory True->False, context7 False->True, redmine True->False, Homebrew True->False
- Exit code 0, dry-run only, no changes written yet

## Concepts
- Hermes profile configuration
- context7 enablement
- dry-run config changes

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
