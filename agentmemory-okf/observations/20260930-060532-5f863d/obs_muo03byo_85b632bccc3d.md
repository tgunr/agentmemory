---
type: CommandRun
title: Hermes CLI argv resolution and PYTHONPATH propagation check
description: Diagnostic Python command run in hermes-agent directory
resource: agentmemory://observation/obs_muo03byo_85b632bccc3d
tags: ["command-line argument resolution", "environment variable propagation", "Python sys.path manipulation", "hermes CLI bootstrap", "commandrun"]
timestamp: 2026-09-30T11:07:03.886274+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 5
confidence: 1
---
# Summary

A diagnostic command was run to inspect how the Hermes CLI resolves command-line arguments and whether PYTHONPATH gets propagated into the environment. The check confirmed PYTHONPATH ends up None after propagation. Although a security scan flagged the nested executable body as HIGH risk, the command was auto-approved and executed successfully.

## Facts
- Executed Python one-liner importing hermes_bootstrap and hermes_cli.kanban_db_dispatch to resolve argv and propagate module import root
- Resolved argv[0] is /Users/davec/.hermes/tools/python-3.14.7+20260901-darwin-arm64/bin/python3; argv includes -I, -c, and an inline script that pops PYTHONHOME, PYTHONPATH, and VIRTUAL_ENV
- After _propagate_module_import_root, PYTHONPATH in env is None
- Command exit code was 0 with no error output
- Security scan flagged command as HIGH risk: nested executable body could not be resolved and nested command analysis was incomplete; auto-approved by smart approval

## Concepts
- command-line argument resolution
- environment variable propagation
- Python sys.path manipulation
- hermes CLI bootstrap

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/tools/python-3.14.7+20260901-darwin-arm64/bin/python3`

_Importance: 5 · Confidence: 1_
