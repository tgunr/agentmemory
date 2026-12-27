---
type: CommandRun
title: SSH log query for DaisyDisk Time Machine volume errors
description: Unified log inspection on mini.local for NSPOSIXError 22 INVALID VOLUME in DaisyDisk cache-delete client
resource: agentmemory://observation/obs_my1i3adv_e2f80780fad3
tags: ["macOS unified logging", "log show command", "NSPOSIXErrorDomain", "errno 22 invalid argument", "DaisyDisk", "Time Machine volume", "BiomeFoundation XPC file manager", "mlhostd", "commandrun"]
timestamp: 2026-12-24T11:51:02.227624+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

An SSH-driven macOS unified log query was run to diagnose repeated disk-space and volume errors involving DaisyDisk and the Time Machine volume. The logs show recurring NSPOSIXErrorDomain Code=22 (INVALID VOLUME) failures from DaisyDisk's cache-delete client, alongside BiomeFoundation file-handler XPC activity from mlhostd. This helps determine whether the volume path is invalid or whether a macOS permission or space-reporting issue is involved.

## Facts
- Command ran via ssh to mini.local using /usr/bin/log show between 2026-12-24 05:11:50 and 05:15:00 with compact style and --info, filtered by errno|ermErr|permErr|NSPOSIXErrorDomain|NSFileWrite|FileManager|createFile|createDirectory|A-Ha|Hunting.
- DaisyDisk[936] and DaisyDisk[936:2147bc4] repeatedly logged publicClientAvailableSpaceForVolume and CacheDeleteCopyAvailableSpaceForVolume failures for /Volumes/Time Machine with Error Domain=NSPOSIXErrorDomain Code=22 "Invalid argument" and UserInfo message=INVALID VOLUME.
- mlhostd[91445] BiomeFoundation logged repeated _BMXPCFileManager._fileHandleForFileAtPath:flags:protection:error XPC calls during the window.
- Command completed successfully with status ok and no error in about 3283 ms; task id run_a8648240c08a43c5964870262840e1e0.

## Concepts
- macOS unified logging
- log show command
- NSPOSIXErrorDomain
- errno 22 invalid argument
- DaisyDisk
- Time Machine volume
- BiomeFoundation XPC file manager
- mlhostd

_Importance: 5 · Confidence: 1_
