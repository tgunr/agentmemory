---
type: CommandRun
title: Dry-run apply_classify with temporary HERMES_HOME config
description: Tested classifier script against a copied default profile config without writing changes
resource: agentmemory://observation/obs_mtf475ci_d9ae959fc26f
tags: ["HERMES_HOME", "Python script dry-run", "config profile", "agentmemory", "canva desktop-commander", "commandrun"]
timestamp: 2026-08-30T01:12:22.477893+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

The user tested the autonomous-agent classifier script against a temporary copy of the default profile config by setting HERMES_HOME to a fake home directory. The direct --config option is unsupported, and the fallback patch failed, so the dry run used /tmp/fakehome/config.yaml. The dry run confirmed it would disable agentmemory but did not show the expected canva/desktop-commander changes and did not write any config.

## Facts
- Copied /Users/davec/.hermes/profiles/default/config.yaml to /tmp/test-am-config.yaml and /tmp/fakehome/config.yaml.
- Ran /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py with --enable context7 --dry-run using HERMES_HOME=/tmp/fakehome.
- Direct invocation with --config /tmp/test-am-config.yaml failed because the script accepts only --enable, --dry-run, and --apply; it reported "unrecognized arguments: --config".
- An attempted inline Python monkeypatch fallback failed with ModuleNotFoundError: No module named 'apply_classify_patch'.
- The successful dry run printed "Planned changes (DRY-RUN, not written)" and only showed "agentmemory: enabled=True -> enabled=False".
- No canva/desktop-commander enabled:false changes appeared in the dry-run output, and the command exited with code 0.

## Concepts
- HERMES_HOME
- Python script dry-run
- config profile
- agentmemory
- canva desktop-commander

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/tmp/test-am-config.yaml`
- `/tmp/fakehome/config.yaml`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 4 · Confidence: 1_
