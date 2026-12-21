---
type: CommandRun
title: basic-pitch venv install failed after TensorFlow deps succeeded
description: Waited on setup process proc_0683efe580b9; exit code 1
resource: agentmemory://observation/obs_mtnc8wgi_1da9a5a23e0a
tags: ["pip install", "basic-pitch", "Python virtualenv", "TensorFlow dependency conflict", "audio transcription setup", "commandrun"]
timestamp: 2026-09-04T19:19:50.605663+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 6
confidence: 1
---
# Summary

The pip install of TensorFlow/librosa/numpy/pretty-midi into /tmp/bp-venv completed successfully, but the chained basic-pitch install or its import smoke test returned exit code 1. Because each stage pipes through `tail -3`, the failure diagnostics were lost, so the basic-pitch installation step needs to be re-run without tail truncation to see the underlying error (likely a dependency resolution conflict against numpy 2.5.2 / protobuf 7.x).

## Facts
- Command: /tmp/bp-venv/bin/pip install "narwhals>=1.0" "numpy>=1.24" librosa pretty-midi "tensorflow>=2.15" then pip install basic-pitch then import verification
- First install block succeeded: tensorflow-2.21.0, keras-3.15.1, numpy-2.5.2, librosa-1.0.0, pretty-midi-0.2.11.post0, narwhals-2.25.0, scipy-1.18.1, numba-0.67.0, scikit-learn-1.9.0, soundfile-0.14.0, protobuf-7.36.1, h5py-3.14.0, mido-1.3.3
- Overall exit_code = 1, so either `pip install basic-pitch` or the `from basic_pitch.inference import predict` check failed
- Output contains only the first `| tail -3` block, so basic-pitch error messages were not captured in the visible output
- Virtualenv location: /tmp/bp-venv; Python version check prints sys.version
- Requested 300s wait was clamped to the 180s configured timeout limit

## Concepts
- pip install
- basic-pitch
- Python virtualenv
- TensorFlow dependency conflict
- audio transcription setup

## Files
- `/tmp/bp-venv`

_Importance: 6 · Confidence: 1_
