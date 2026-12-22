---
type: FileRead
title: AppState.swift live and push-to-talk audio flow
description: Read chunk of Freefall app state covering live and push-to-talk audio methods
resource: agentmemory://observation/obs_mxxgljfw_63598eeecebf
tags: ["Swift app state lifecycle", "audio capture", "live conversation session", "push-to-talk", "microphone selection and permission", "overlay state machine", "fileread"]
timestamp: 2026-12-21T15:58:09.836322+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 2
confidence: 1
---
# Summary

The read exposed Swift app-state methods for live conversation and push-to-talk voice input, including microphone setup, session lifecycle, overlay state changes, and answer or problem display. This is useful for understanding Freefall audio capture and companion UX behavior without changing code.

## Facts
- Read a chunk from /Users/davec/Work/freefall/app/Sources/FreefallApp/AppState.swift starting at line 1320 with limit 80; the file has 1626 total lines.
- Live mode: startLive stops listening, assigns mic.deviceID = chosenMicrophone, begins audio capture with requiresLive true, starts the microphone, sets live true and liveDetail "Starting", then starts the session live when connected or connects when not connecting, and sets overlay state to .listening.
- Push-to-talk startListening is documented as holding Control-Space; it stops session speaking, requires not listening and not live, and without disclosureAccepted sets needsDisclosure and shows disclosure; a readiness problem for .spoken notifies a CompanionNotice and sets .error.
- When connected or available, startListening resumes input, calls session beginTalk, starts audio capture with requiresLive false, and on success sets listening true and overlay .listening; microphone failure ends capture and shows "Microphone unavailable".
- stopListening guards listening and not live, stops microphone and audio capture, calls session endAudio, and sets overlay .thinking; endLive guards live, stops microphone and capture, optionally calls session stopLive, resets mic level to 0, and sets overlay .idle.
- chosenMicrophone returns nil when companion.microphoneUID is nil, otherwise resolves the UID through MicrophoneChoice.resolve with microphones.inputDevices() and returns the device id.
- showAnswer trims whitespace and ignores empty text or forcedMode non-nil for the first-run dry run, then sets answer, clears answerNote, and sets answerIsProblem false; showProblem trims non-empty text for the answer card "What happened".

## Concepts
- Swift app state lifecycle
- audio capture
- live conversation session
- push-to-talk
- microphone selection and permission
- overlay state machine

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallApp/AppState.swift`

_Importance: 2 · Confidence: 1_
