---
type: conversation
title: Freefall speech readback traced to app-side cutoff; build and tests summarized
description: Background process batch: successful build, complete uncut guide-mode readback, two real constraints, cleanup and next manual test
resource: agentmemory://observation/obs_mxxhgme8_eec9b8e74b0e
tags: ["macOS speech synthesis truncation", "SystemSpeech / NSSpeechSynthesizer", "MacinTalk AU audio session teardown", "Swift small-string inlining and strings inspection", "macOS app signing identity and permissions (Screen Recording, Accessibility, Microphone)", "dry-run input tap and nack user-input", "background process monitoring and cleanup", "conversation"]
timestamp: 2026-12-21T16:22:20Z
source: agentmemory
session_id: hermes-45e51d7be067d169b5683df8f3500d19a6f260e837febdcc2807c4f2ff72c5f9
importance: 7
confidence: 1
---
# Summary

The batch confirmed the build is stable and that speech synthesis itself completes a full 282-char answer without truncation, so the readback cutoff lives in the app (stopSpeak or audio-session teardown) rather than the brain. Two constraints were recorded: --no-capture cannot plan without a frame, and the dry-run input tap misinterprets ambient keystrokes as takeover. The test brain was cleaned up and a manual 15-second reproduction was requested.

## Facts
- `make app` succeeded twice (~33 s) with stable "Freefall Local Signing" identity, so Screen Recording/Accessibility/Microphone grants survive; app/build/Freefall.app contains new speech trace literals "Freefall speech:", "engine set (enabled:", "live voice flushed …".
- Two remaining trace literals are ≤15-byte constants the Swift compiler inlines as small-string immediates, so they do not appear in `strings` output; they are compiled in.
- Guide-mode run with capture produced a complete uncut readback: 282 chars / 3 sentences; "Freefall speech: started 282 chars" at 10:18:57.760 and "finished" at 10:19:15.624 — 18 s, finished, not cancelled.
- Brain → wire → SystemSpeech does not truncate; the cut is app-side, likely a `stopSpeak` caller or MacinTalk AU session teardown; OS log showed that extension re-requested and underflowing every few seconds during the session.
- Guide mode with `--no-capture` fails with `error: Task failed: no frames captured` — the brain refuses to plan without a frame.
- Dry-run got `nack user-input` at 1.71 s and stopped; the CLI input tap counted ambient keystrokes as a takeover, same mechanism as the app's Drive/Dry-run, and it is not wired to speech so it cannot be the readback culprit.
- Cleanup done: test brain on ws://127.0.0.1:8765 (PID 22949) killed; port free so the app can start its own brain.
- Next step: open app/build/Freefall.app, hold ⌃Space, ask something with a several-sentence answer (e.g. "explain in three sentences what a scree slope is"), then say "done" so the trace can be read and the cutoff named.

## Concepts
- macOS speech synthesis truncation
- SystemSpeech / NSSpeechSynthesizer
- MacinTalk AU audio session teardown
- Swift small-string inlining and strings inspection
- macOS app signing identity and permissions (Screen Recording, Accessibility, Microphone)
- dry-run input tap and nack user-input
- background process monitoring and cleanup

## Files
- `/Users/davec/Work/freefall/app/build/Freefall.app`
- `/Users/davec/Work/freefall`

_Importance: 7 · Confidence: 1_
