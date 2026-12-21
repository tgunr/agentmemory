---
type: CommandRun
title: Verified Freefall selftest processes and copied dry-run screenshot
description: Checked running Freefall app and Ollama-backed local server, then copied a self-test image.
resource: agentmemory://observation/obs_mxw05xxd_6f924d37a2e0
tags: ["Freefall app", "local CLI server", "Ollama qwen3-vl:4b-instruct", "screenshot verification", "commandrun"]
timestamp: 2026-12-20T15:30:22.081610+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 2
confidence: 1
---
# Summary

The command confirmed the Freefall GUI and local CLI server were both active, and inventoried generated onboarding screenshots. Copying the dry-run screenshot to a new path likely prepares it for review or later verification.

## Facts
- Process PID 47020 is running /Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall for 01:36.
- Process PID 47023 is running .venv python -m freefall.cli serve on 127.0.0.1:8765 with --app-provider ollama:qwen3-vl:4b-instruct for 01:36.
- Selftest screenshots in /tmp/ff-selftest include onboarding-disclosure.png at 119476 bytes, onboarding-dry-run.png at 138913 bytes, and onboarding-model.png at 72351 bytes, dated Dec 20 09:23.
- Copied /tmp/ff-selftest/onboarding-dry-run.png to /tmp/freefall-selftest-dryrun.png and printed copied.

## Concepts
- Freefall app
- local CLI server
- Ollama qwen3-vl:4b-instruct
- screenshot verification

## Files
- `/tmp/ff-selftest/onboarding-dry-run.png`
- `/tmp/freefall-selftest-dryrun.png`
- `/tmp/ff-selftest/onboarding-disclosure.png`
- `/tmp/ff-selftest/onboarding-model.png`
- `/Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall`

_Importance: 2 · Confidence: 1_
