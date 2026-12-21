---
type: CommandRun
title: basic-pitch import fails due to missing mir_eval dependency
description: pip install into /tmp/bp-venv then import test failed
resource: agentmemory://observation/obs_mtnccz2d_0f2c0d459b14
tags: ["Python package dependency", "pip --no-deps missing transitive dependency", "virtual environment", "audio pitch detection", "基本音高 (basic-pitch)", "commandrun"]
timestamp: 2026-09-04T19:23:00.609137+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 5
confidence: 1
---
# Summary

An attempt to install basic-pitch and its audio/MIDI dependencies into /tmp/bp-venv completed, but importing basic_pitch.inference failed because mir_eval, required by basic_pitch/note_creation.py, is missing. basic-pitch was installed with --no-deps, so its transitive dependencies were not pulled in automatically.

## Facts
- basic-pitch installed with --no-deps into /tmp/bp-venv (Python 3.12)
- Separately installed: librosa, pretty-midi, resampy, onnxruntime, scipy
- Import test `from basic_pitch.inference import predict` failed
- ModuleNotFoundError: No module named 'mir_eval' at /tmp/bp-venv/lib/python3.12/site-packages/basic_pitch/note_creation.py line 21
- pip reported dependency resolver conflicts (informational warning)
- Shell exit code was 0 despite the error output

## Concepts
- Python package dependency
- pip --no-deps missing transitive dependency
- virtual environment
- audio pitch detection
- 基本音高 (basic-pitch)

## Files
- `/tmp/bp-venv/lib/python3.12/site-packages/basic_pitch/note_creation.py`
- `/tmp/bp-venv/bin/pip`
- `/tmp/bp-venv/bin/python`

_Importance: 5 · Confidence: 1_
