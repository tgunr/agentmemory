---
type: file_edit
title: MANIFEST.md updated with failed uv cache prune
description: Patch recorded that uv cache prune timed out and left the cache unchanged
resource: agentmemory://observation/obs_muqovn1a_0923f6f1d723
tags: ["uv cache prune", "uv cache lock timeout", "pip cache purge", "uv cache clean", "wedged uv processes", "file_edit"]
timestamp: 2026-10-02T08:16:27.740292+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 6
confidence: 1
---
# Summary

A patch to MANIFEST.md corrected the cache-prune status after a uv cache prune attempt failed with a 300 s lock timeout. The edit replaces an outdated note that prune had already run successfully with details showing the cache was unchanged and several long-lived uv processes may be wedged. This matters so future maintenance does not falsely assume the cache was pruned or force cleanup while lock holders remain.

## Facts
- Updated /Users/davec/python-backup-20261002/MANIFEST.md to document that uv cache prune was attempted on 2026-10-02 and FAILED after timing out at 300 s waiting on ~/.cache/uv/.lock.
- The uv cache was never modified by the failed prune; pip cache purge in the same run succeeded, reducing usage from 1.8 G -> 148 K.
- The prior statement that uv cache prune already ran and correctly kept referenced entries was replaced with the failed/timeout/no-modification record.
- Do not assume the prune succeeded and do not use --force while other uv processes hold the lock; nine uv processes held it at failure: five Hermes uv-0.12.3 processes at ~46 h elapsed and two /opt/homebrew/bin/uv processes at ~43 h, which look wedged rather than busy.
- Investigate those wedged uv processes before retrying; uv cache clean would reclaim the space but forces re-download of all wheels.

## Concepts
- uv cache prune
- uv cache lock timeout
- pip cache purge
- uv cache clean
- wedged uv processes

## Files
- `/Users/davec/python-backup-20261002/MANIFEST.md`

_Importance: 6 · Confidence: 1_
