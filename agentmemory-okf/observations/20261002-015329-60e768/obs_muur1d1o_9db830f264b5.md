---
type: CommandRun
title: Cleaned /tmp QC temp artifacts and verified live command aliases
description: Post-tool temp cleanup and command mapping verification
resource: agentmemory://observation/obs_muur1d1o_9db830f264b5
tags: ["temporary file cleanup", "shell command aliases", "Hermes agent config", "security scan auto-approval", "commandrun"]
timestamp: 2026-10-05T04:27:58.665551+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 6
confidence: 1
---
# Summary

A terminal cleanup removed 14 temporary QC files under /tmp and checked for leftovers, then inspected live root command mappings in the Hermes config. The cleanup was flagged by a security scan as a critical mass deletion and auto-approved; the command exited 0. Verification showed the expected command entries, with several paths truncated in the 88-character display.

## Facts
- Cleanup command removed 14 /tmp/qc-* temporary files, scripts, JSON, YAML, and output artifacts; a follow-up ls produced no leftover qc lines, and the command exited 0.
- Inspected live root command mappings in /Users/davec/.hermes/config.yaml.
- action maps to /usr/bin/python3 ~/.hermes/scripts/action.py "$1"; am maps to /usr/bin/python3 ~/.hermes/scripts/am.py "$@".
- classify maps to /usr/bin/python3 ~/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts.
- session-merge and session-move both map to /usr/bin/python3 ~/sources/hermes-knowledge/skills/autonomous-ai-agents/hermes-workspace.
- session-transfer maps to /usr/bin/python3 ~/sources/hermes-knowledge/skills/rare/session-transfer/scripts/transfe, truncated by the 88-character display.
- token-audit maps to /usr/bin/python3 ~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token, truncated by the display.
- optimize, apply, and apply-show all map to /Users/davec/.hermes/hermes-agent/.venv/bin/python3 ~/sources/hermes-knowledge/skills/au, truncated by the display.
- Security scan flagged CRITICAL mass file deletion: 14 non-build files deleted within 20s in a root path; it was auto-approved by smart approval.

## Concepts
- temporary file cleanup
- shell command aliases
- Hermes agent config
- security scan auto-approval

## Files
- `/Users/davec/.hermes/config.yaml`
- `/tmp/qc-apply-pin.py`
- `/tmp/qc-check.py`
- `/tmp/qc-dryrun-copy.yaml`
- `/tmp/qc-dryrun.py`
- `/tmp/qc-inventory.py`
- `/tmp/qc-postcheck.py`
- `/tmp/qc-pre.py`
- `/tmp/qc-seven-final.json`
- `/tmp/qc-seven.json`
- `/tmp/qc-seven.py`
- `/tmp/qc-seven2.py`
- `/tmp/qc-seven3.py`
- `/tmp/qc-shells.py`
- `/tmp/qc-pin-out`

_Importance: 6 · Confidence: 1_
