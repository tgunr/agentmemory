---
type: CommandRun
title: Freefall self-test executed successfully
description: Dry-run self-test of Freefall macOS app with demo provider
resource: agentmemory://observation/obs_mxvzxn96_4ed1f9d7fffc
tags: ["self-test", "dry-run mode", "macOS app bundle", "fake:demo provider", "commandrun"]
timestamp: 2026-12-20T15:23:55.002426+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

The Freefall macOS application self-test was executed in dry-run mode with the fake:demo provider. The test completed successfully (exit=0), producing result.json with ok=true and generating onboarding screenshots and a brain log in /tmp/ff-selftest. The command was auto-approved despite being flagged for a delete operation in a root path.

## Facts
- Command ran Freefall.app --self-test writing output to /tmp/ff-selftest
- Exit code 0, status ok, duration 5830ms
- result.json: ok=true, demo="done", provider="Demo", provider_spec="fake:demo"
- Brain connected in dry-run mode, planned_steps=5, port=63996
- disclosure_gate_held=true, disclosure_accepted_at_start=false
- brain_bundled=false, using .venv Python 3.13.9
- Command flagged for delete in root path, auto-approved by smart approval
- Output files: result.json, brain.log, onboarding-disclosure.png, onboarding-dry-run.png, onboarding-model.png

## Concepts
- self-test
- dry-run mode
- macOS app bundle
- fake:demo provider

## Files
- `/tmp/ff-selftest/result.json`
- `/tmp/ff-selftest/brain.log`
- `/Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall`

_Importance: 5 · Confidence: 1_
