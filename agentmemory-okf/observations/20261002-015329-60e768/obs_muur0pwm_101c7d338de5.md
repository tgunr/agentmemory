---
type: Observation
title: Patch hermes-config-audit Python interpreter guidance
description: Skill patch updates Hermes config audit command pinning and YAML validation guidance.
resource: agentmemory://observation/obs_muur0pwm_101c7d338de5
tags: ["Hermes config audit", "Python interpreter pinning", "PyYAML import", "venv path", "skill patch", "quick_commands", "yaml.safe_dump avoidance", "observation"]
timestamp: 2026-10-05T04:27:28.674714+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 6
confidence: 1
---
# Summary

A skill_manage patch updated the hermes-config-audit skill with stricter guidance for pinning Python interpreters in quick_commands and validating config edits. The change is important because a wrong interpreter or missing yaml import can make configuration edits silently no-op or apply with the wrong environment.

## Facts
- skill_manage patch for skill hermes-config-audit succeeded; 1 operation applied.
- New guidance says never leave quick_commands.*.command on bare python3 because PATH resolves to different interpreters: login zsh /usr/bin/python3 3.9.6, login bash pyenv 3.13.2, desktop/gateway Hermes tools 3.14.7.
- Pin argv[0] to /usr/bin/python3 for stdlib and system-PyYAML scripts, and to ~/.hermes/hermes-agent/.venv/bin/python3 for optimize/apply/apply-show that need yaml plus hermes_cli.
- Do not pin to ~/.hermes/tools/python-3.14.7+* because it is date-stamped without a stable alias, and do not pin to a pyenv shim.
- After a root pin, also pin every profiles/*/config.yaml because profiles are standalone copies.
- Use line-oriented replacement only and never yaml.safe_dump; keep backups under ~/.hermes/backups/.
- import yaml may fail under plain python3 on PATH; a script dying on import can leave hermes config edit appearing to succeed but doing nothing.
- Run validation scripts with ~/.hermes/hermes-agent/.venv/bin/python3, which has yaml; venv/ without the dot is the old path and the live tree is .venv/.
- The patch replaced the prior guidance that referenced ~/.hermes/hermes-agent/venv/bin/python3.

## Concepts
- Hermes config audit
- Python interpreter pinning
- PyYAML import
- venv path
- skill patch
- quick_commands
- yaml.safe_dump avoidance

_Importance: 6 · Confidence: 1_
