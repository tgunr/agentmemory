---
type: CommandRun
title: Client guide log reveals screen capture permission failure
description: After a 50-second wait, tail showed a brain client task failing because no screen frames were captured.
resource: agentmemory://observation/obs_mxxhbxa4_057929ac721e
tags: ["macOS Screen Recording permission", "Accessibility permission", "screen capture frames", "AI brain client", "commandrun"]
timestamp: 2026-12-21T16:18:40.828116+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

The command waited 50 seconds and read the tail of the local client guide log. The log showed an AI screen-based task failing almost immediately because no frames were captured, likely due to macOS screen recording or accessibility permissions.

## Facts
- Command: sleep 50; tail -20 /Users/davec/.hermes/profiles/develop/cache/scratch/client_guide.log; completed with exit code 0 after about 50228 ms.
- Log shows connection to brain in guide mode and session s_c858e69a391044faa6a32b7b0ca65293 with brain=freefall/0.2, provider=kilo:kilo-auto/efficient, decider=openai:gpt-6-luna, and stt=openai:gpt-4o-mini-transcribe.
- User prompt was: "In three sentences, explain what a scree slope is. Answer in plain prose." Task id 1810887042100002 became active and then stopped.
- At 6.59s the log recorded: error error: Task failed: no frames captured (Screen Recording permission? The Mac app also holds frames while Accessibility is off or a focused password field cannot be hidden).
- After the failure the app returned to the Listening label.

## Concepts
- macOS Screen Recording permission
- Accessibility permission
- screen capture frames
- AI brain client

## Files
- `/Users/davec/.hermes/profiles/develop/cache/scratch/client_guide.log`

_Importance: 4 · Confidence: 1_
