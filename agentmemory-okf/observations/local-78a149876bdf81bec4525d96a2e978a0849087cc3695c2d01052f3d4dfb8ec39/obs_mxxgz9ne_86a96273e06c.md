---
type: CommandRun
title: Queried macOS speech synthesis logs
description: Filtered last 3 hours of speech-related process logs
resource: agentmemory://observation/obs_mxxgz9ne_86a96273e06c
tags: ["macOS unified logs", "speech synthesis diagnostics", "corespeechd", "on-device model compilation", "NSCocoaErrorDomain Code=260", "commandrun"]
timestamp: 2026-12-21T16:08:50.330047+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

The diagnostic command completed successfully but did not surface speechsynthesisd-specific stop or interrupt events. It did reveal corespeechd on-device compilation and cached-IR maintenance errors, which may be relevant to speech asset availability but do not establish a synthesis interruption.

## Facts
- The command searched the last 3 hours of macOS unified logs for speech-related processes and filtered for freefall, interrupt, stop, error, or queue terms.
- No direct speechsynthesisd entries appeared in the filtered output; the matching entries were from corespeechd.
- corespeechd logged that second-pass on-device model compilation finished with error (null) at 2026-12-21 08:00:23.555.
- corespeechd logged that compiling the Mitigation asset override into the on-device cache completed with error (null).
- corespeechd logged a failure to fetch files in the bnns cached IR folder, reporting NSCocoaErrorDomain Code=260.

## Concepts
- macOS unified logs
- speech synthesis diagnostics
- corespeechd
- on-device model compilation
- NSCocoaErrorDomain Code=260

_Importance: 4 · Confidence: 1_
