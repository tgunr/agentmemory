---
type: CommandRun
title: pip install packaging blocked by PEP 668 on Homebrew Python 3.13 and 3.14
description: Ran shell loop checking two brew Python installs and attempting to install packaging
resource: agentmemory://observation/obs_muqmxdc0_ba477ccd6326
tags: ["PEP 668 externally managed Python environment", "Homebrew Python pip package management", "--break-system-packages override", "commandrun"]
timestamp: 2026-10-02T07:21:49.245428+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 4
confidence: 1
---
# Summary

Attempted to install the missing 'packaging' package for two Homebrew Python installations (3.13 and 3.14) to clear pip check warnings. Both installations are externally managed per PEP 668, which blocks pip installs without --break-system-packages. The brew formulas remain cleanly owned by Homebrew, so no system modification occurred.

## Facts
- Tested /opt/homebrew/opt/python@3.13/bin/python3.13 and /opt/homebrew/opt/python@3.14/bin/python3.14
- Both report: wheel 0.47.0 requires packaging, which is not installed
- pip install --quiet --upgrade packaging failed on both with PEP 668 externally managed environment error
- Error hint suggests passing --break-system-packages to override
- pip check still shows the same missing packaging requirement after install attempt
- brew list confirms brew still owns python-tk@3.13, python@3.13, python@3.14
- Exit code 0, duration 4.96 seconds, output 1156 bytes

## Concepts
- PEP 668 externally managed Python environment
- Homebrew Python pip package management
- --break-system-packages override

## Files
- `/opt/homebrew/opt/python@3.13/bin/python3.13`
- `/opt/homebrew/opt/python@3.14/bin/python3.14`

_Importance: 4 · Confidence: 1_
