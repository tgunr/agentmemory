---
type: CommandRun
title: Diagnosed uv cache lock held by multiple live uv processes
description: Post-failed-prune check of uv/pip cache sizes, lock holders, and process state
resource: agentmemory://observation/obs_muqotcn0_38c379e75a2b
tags: ["uv cache", "uv lock file", "lsof", "pip cache", "disk cleanup prune", "commandrun"]
timestamp: 2026-10-02T08:14:40.954148+00:00
source: agentmemory
session_id: 20261002_015723_3de3f1
importance: 4
confidence: 1
---
# Summary

A diagnostic command found a 22G uv cache and eight live uv processes holding the cache lock, while the pip cache is only 148K. The lock file is zero-byte with an Aug 16 mtime, and the cache directory was last modified Oct 2 03:02, about 12 minutes before the check. This indicates active uv usage, so cache pruning or cleanup must account for open handles and running processes.

## Facts
- /Users/davec/.cache/uv is 22G; /Users/davec/Library/Caches/pip is 148K.
- lsof shows uv PIDs 38594, 73171, 73175, 76151, 76333, 76578, 76749, and 82187 all have /Users/davec/.cache/uv/.lock open with FD 9u.
- Live uv processes include /Users/davec/.hermes/tools/uv-0.12.3-darwin-arm64/uv and /opt/homebrew/bin/uv, with elapsed times from about 19:47:21 to 01-21:32:50.
- /Users/davec/.cache/uv/.lock is a 0-byte file with mtime Aug 16 13:52 and permissions rwxrwxrwx, plus com.apple.provenance 11.
- The /Users/davec/.cache/uv directory mtime was Oct 2 03:02, while the check ran Fri Oct 2 03:14:40 CDT 2026.

## Concepts
- uv cache
- uv lock file
- lsof
- pip cache
- disk cleanup prune

## Files
- `/Users/davec/.cache/uv`
- `/Users/davec/.cache/uv/.lock`
- `/Users/davec/Library/Caches/pip`
- `/Users/davec/.hermes/tools/uv-0.12.3-darwin-arm64/uv`
- `/opt/homebrew/bin/uv`

_Importance: 4 · Confidence: 1_
