---
type: CommandRun
title: Installed demucs audio separation package and verified CLI
description: Python 3.13.2 environment, pip install demucs, confirmed demucs.separate help output
resource: agentmemory://observation/obs_mtnbcv99_721db2be90bc
tags: ["demucs", "audio source separation", "Python package installation", "CLI tool verification", "commandrun"]
timestamp: 2026-09-04T18:54:56.057055+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to check Python version, install the demucs audio source separation library, and verify its CLI help output. Python 3.13.2 is present, demucs installed cleanly, and the `demucs.separate` command works with standard separation options.

## Facts
- Python version is 3.13.2
- demucs package installed successfully via pip with exit code 0
- demucs CLI command `demucs.separate` is available and responds to --help
- demucs supports options: model selection (-n), device (-d), output dir (-o), stems (--two-stems), shifts, overlap, segment, clip mode, output format (flac/mp3), jobs (-j)

## Concepts
- demucs
- audio source separation
- Python package installation
- CLI tool verification

## Files
- `python3`
- `demucs`

_Importance: 5 · Confidence: 1_
