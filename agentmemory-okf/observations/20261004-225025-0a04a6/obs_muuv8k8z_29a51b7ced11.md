---
type: CommandRun
title: Inspect Python 3.14.7 toolchain and pip availability
description: Diagnostic check of a bundled Python 3.14.7 install and its site-packages
resource: agentmemory://observation/obs_muuv8k8z_29a51b7ced11
tags: ["Python 3.14", "pip 26.2.1", "site-packages", "Tirith security scanning", "nested command detection", "commandrun"]
timestamp: 2026-10-05T06:25:33.054682+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 2
confidence: 1
---
# Summary

The command inspected a bundled Python 3.14.7 installation to confirm its interpreter path, existing packages, and pip functionality. The environment is minimal (only pip and its dist-info), and pip is functional. The run succeeded but triggered a security policy flag on the nested/dynamic shell construct, which was auto-approved.

## Facts
- Resolved target binary: /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3.14
- Its site-packages contained only README.txt, pip, and pip-26.2.1.dist-info
- pip 26.2.1 works, reported from /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/lib/python3.14/site-packages/pip under python 3.14
- Command exited 0 but was flagged by security scan (Tirith, HIGH: nested executable body could not be resolved / incomplete nested command analysis) and auto-approved by smart approval

## Concepts
- Python 3.14
- pip 26.2.1
- site-packages
- Tirith security scanning
- nested command detection

## Files
- `/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3.14`
- `/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/lib/python3.14/site-packages`

_Importance: 2 · Confidence: 1_
