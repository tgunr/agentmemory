---
type: CommandRun
title: Listed rj_ project scratch and temp files
description: Terminal ls command verified existence of Python scripts, shell script, manifest, and covers directory
resource: agentmemory://observation/obs_mxyxp4zm_36befcf1bb28
tags: ["terminal file listing", "scratch scripts", "/tmp artifacts", "commandrun"]
timestamp: 2026-12-22T16:44:37.378101+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 3
confidence: 1
---
# Summary

A terminal command listed several project-related files across scratch and temp directories. All target files (two Python scratch scripts, a shell script, a gather script, a manifest JSON, and a covers directory) exist and are readable, confirming the command succeeded with exit code 0.

## Facts
- Command: ls -la on /home/davec/.hermes/cache/scratch/rj_tag.py, rj_restructure.py and /tmp/rj_gather.py, rj_dates.sh, rj_manifest.json, rj_covers
- rj_tag.py: 3168 bytes, Dec 22 09:05
- rj_restructure.py: 1365 bytes, Dec 22 09:53
- rj_dates.sh: 328 bytes, executable, Dec 22 08:47
- rj_gather.py: 1910 bytes, Dec 22 08:47
- rj_manifest.json: 28175 bytes, Dec 22 08:47
- rj_covers/: directory, 2400 bytes, Dec 22 09:03
- Exit code 0, no error

## Concepts
- terminal file listing
- scratch scripts
- /tmp artifacts

## Files
- `/home/davec/.hermes/cache/scratch/rj_tag.py`
- `/home/davec/.hermes/cache/scratch/rj_restructure.py`
- `/tmp/rj_gather.py`
- `/tmp/rj_dates.sh`
- `/tmp/rj_manifest.json`
- `/tmp/rj_covers`

_Importance: 3 · Confidence: 1_
