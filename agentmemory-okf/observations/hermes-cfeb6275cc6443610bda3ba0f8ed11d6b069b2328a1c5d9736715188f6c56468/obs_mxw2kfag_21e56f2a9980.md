---
type: conversation
title: Freefall app built and installed with Kilo provider branch
description: Background process proc_18997677cd91 completed; app installed to /Applications running Kilo brain
resource: agentmemory://observation/obs_mxw2kfag_21e56f2a9980
tags: ["Kilo provider integration", "macOS app code signing and installation", "Privacy permissions screen recording accessibility", "API key unverified save flow", "conversation"]
timestamp: 2026-12-20T16:37:37Z
source: agentmemory
session_id: hermes-cfeb6275cc6443610bda3ba0f8ed11d6b069b2328a1c5d9736715188f6c56468
importance: 6
confidence: 1
---
# Summary

A background pytest/build process completed normally and produced a signed Freefall app built from the compatible branch, installed to /Applications, and launched with the Kilo provider as its brain. The self-test passed with the disclosure gate held, but screen-recording and accessibility permissions still need to be granted in System Settings for the installed copy. The branch adds a Kilo AI gateway provider across Python, Swift, and Rust layers with an unverified key save flow since the gateway /models endpoint is public.

## Facts
- Commit 362d007 on branch compatible; app built via make app (release, signed with Freefall Local Signing identity) to app/build/Freefall.app
- Replaced /Applications/Freefall.app via ditto; previous app set aside at app/build/Freefall-previous-installed.app; codesign --verify --deep --strict OK
- Launched pid 2681; brain pid 2687 running freefall.cli serve --host 127.0.0.1 --port 8765 --app-provider kilo:kilo-auto/efficient
- Self-test: ok: true, planned_steps: 5, disclosure_gate_held: true, 0.3 s
- readiness.json: provider Kilo, microphone allowed, but screen-recording and accessibility still false for /Applications copy
- Python provider: src/freefall/providers/kilo.py uses https://api.kilo.ai/api/gateway, KILO_API_KEY/KILOCODE_API_KEY, streams content, drops reasoning, no reasoning_effort
- KeyCheck.route has checksKey: false → Plan.noFreeCheck/Verdict.noFreeCheck saves key unverified and sends nothing; button reads Save key
- Swift app: Kilo in BrainLaunch.providers default kilo-auto/efficient; disclosure names Kilo Code and Kilo Code (Anthropic model)
- Rust: clients/core/src/disclosure.rs names Kilo Code

## Concepts
- Kilo provider integration
- macOS app code signing and installation
- Privacy permissions screen recording accessibility
- API key unverified save flow

## Files
- `/Users/davec/Work/freefall`
- `app/build/Freefall.app`
- `/Applications/Freefall.app`
- `app/build/Freefall-previous-installed.app`
- `src/freefall/providers/kilo.py`
- `clients/core/src/disclosure.rs`
- `readiness.json`
- `tested_models.json`

_Importance: 6 · Confidence: 1_
