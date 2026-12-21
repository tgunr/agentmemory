---
type: CommandRun
title: Inspected hermes-webui repo, bootstrap.py history, and requirements
description: Read-only terminal inspection in /Users/davec/hermes-webui
resource: agentmemory://observation/obs_muuq6gvz_4475d27debaa
tags: ["Git repository history inspection", "Hermes Web UI", "bootstrap.py launcher", "Python dependency management", "optional dependencies", "packaged Hermes Agent discovery", "commandrun"]
timestamp: 2026-10-05T04:03:57.309182+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 2
confidence: 1
---
# Summary

The terminal inspected the hermes-webui repository, its bootstrap.py history, and Python dependency configuration. HEAD is at the exp-v0.52.264 release merge, the working tree is clean, and bootstrap.py has recent fixes around packaged agent discovery, NixOS runtime hardening, isolated deployments, and launcher execution. The requirements file separates core dependencies from optional features such as Edge TTS, system metrics, and Office document preview.

## Facts
- Repository HEAD is e168b67e, a merge of pull request #7307 from nesquena/release/exp-v0.52.264.
- Recent history includes ebc631f5 "Release exp-v0.52.264: fast regenerate via bounded sidecar-anchored tail read (#7204, @webtecnica)", merge 134327aa for PR #7204, lint commit 3fac79bb, and b36fbdd6 fix(regeneration): refuse bounded tail on in-tail duplicate keys plus real WAL interleaving test (#6826 r5).
- Working tree is clean; git status --short produced no entries.
- bootstrap.py history includes 9bd96fb7 fix(#2422): support packaged Hermes Agent discovery; 70514549 fix(#2422): harden NixOS packaged runtime; 9969196e stage #4626 (perejaslav): suppress Windows console window on WebUI restart (#4653); 11625aac fix(bootstrap): discover agent installed as root (FHS) or behind the bash launcher; e77ca8db fix(#2698): keep the pinned home across isolated fallbacks; f086158c fix(#2698): keep isolated deployments on their own state and profile roots; a308fdd5 release: v0.51.494 — TLS-aware launcher health probes (#4412); and 5bffddd9 fix(#3914): track bootstrap launcher as executable.
- requirements.txt lists hard dependencies pyyaml>=6.0 and cryptography>=42.0; comments note all heavy ML/agent dependencies live in the Hermes agent venv.
- Optional edge-tts enables server-side Microsoft Edge TTS voices for Settings to Voice to TTS Engine to Edge TTS; if absent, the /api/tts endpoint returns 503 with an install hint.
- Optional psutil>=5.9 is for macOS/non-procfs CPU and RAM system-health metrics; Linux uses procfs without it.
- Optional python-docx>=1.1.2, openpyxl>=3.1.5, and python-pptx>=1.0.2 enable .docx/.xlsx/.pptx workspace preview/edit support; workspace file routes return 503 with an install hint when absent.

## Concepts
- Git repository history inspection
- Hermes Web UI
- bootstrap.py launcher
- Python dependency management
- optional dependencies
- packaged Hermes Agent discovery

## Files
- `/Users/davec/hermes-webui/requirements.txt`
- `/Users/davec/hermes-webui/bootstrap.py`

_Importance: 2 · Confidence: 1_
