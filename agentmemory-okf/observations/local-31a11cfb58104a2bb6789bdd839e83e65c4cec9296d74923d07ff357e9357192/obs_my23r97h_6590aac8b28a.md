---
type: CommandRun
title: Music app assertion failure investigation via log show
description: Terminal command queried macOS unified logs for Music process errors around 14:16:00-14:16:26
resource: agentmemory://observation/obs_my23r97h_6590aac8b28a
tags: ["macOS unified logging", "Music app assertion failure", "err -54", "MediaPlaybackCore", "StoreAppleMusicDownloadAndLease", "commandrun"]
timestamp: 2026-12-24T21:57:32.381840+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 4
confidence: 1
---
# Summary

A terminal command queried macOS unified logs for the Music app to investigate playback assertion failures. The output revealed repeated err == (-54) assertion failures from com.apple.amp.core:assertions at 14:16:25, preceded by MediaPlaybackCore assertion invalidation and a MediaServices SQL process assertion acquisition failure at 14:16:00, along with a StoreAppleMusicDownloadAndLease request to Apple's playback dispatch endpoint. This indicates an Apple Music playback/lease assertion issue warranting further diagnosis.

## Facts
- Command ran log show filtering process == "Music" between 2026-12-24 14:16:00 and 14:16:26, plus an error predicate for "err == (-54)"
- Found repeated "Assertion failure: err == (-54)" errors at 14:16:25.785983 from [com.apple.amp.core:assertions], PID 34799
- Earlier at 14:16:00: assertion failure "(stableVariantMetadata != nullptr)", MediaPlaybackCore assertion invalidation logs, and MediaServices SQL failure "failed to acquire process assertion [database transaction]"
- StoreAppleMusicDownloadAndLease(-1405657112) was created and scheduled, with URL https://play.itunes.apple.com/WebObjects/MZPlay.woa/wa/subPlaybackDispatch
- Command completed successfully in 3395ms with is_error=false and error_message=null

## Concepts
- macOS unified logging
- Music app assertion failure
- err -54
- MediaPlaybackCore
- StoreAppleMusicDownloadAndLease

_Importance: 4 · Confidence: 1_
