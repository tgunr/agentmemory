---
type: architecture
title: agentmemory log locations and disk-fill control on this Mac: live logs are /tmp/
description: agentmemory log locations and disk-fill control on this Mac: live logs are /tmp/agentmemory.stdout.log and /tmp/agentmemory.stderr.log, written by launchd (StandardOutPath/StandardErrorPath in ~/Libra
resource: agentmemory://memory/mem_mxmt0e7f_53c4402a6b79
tags: ["agentmemory", "log rotation", "disk usage", "launchd", "iii engine", "gzip archives"]
timestamp: 2026-12-14T05:00:09.957Z
source: agentmemory
strength: 7
---
# Content

agentmemory log locations and disk-fill control on this Mac: live logs are /tmp/agentmemory.stdout.log and /tmp/agentmemory.stderr.log, written by launchd (StandardOutPath/StandardErrorPath in ~/Library/LaunchAgents/com.github.agentmemory.plist). The iii engine at info level spams 'Checking trigger scope'/'Trigger scope does not match event scope' per event, tens of MB per hour. Rotation: ~/.agentmemory/rotate-agentmemory-logs.sh run by LaunchAgent com.davec.agentmemory-logrotate (StartInterval 900, RunAtLoad, logs to ~/.agentmemory/logs/rotate.log). It copy-truncates at 50MB so disk is reclaimed while iii keeps its fd, gzips archives into ~/.agentmemory/logs/ and keeps the newest 7 per stream (~250:1 compression, each archive tens of MB). Other unrotated logs worth watching: ~/.hermes/agentmemory_observer_debug.log and ~/.hermes/logs/gateway.error.log. The real DB is ~/data/agentmemory/data/state_store.db (a directory), not a log. Quick check: ls -lh /tmp/agentmemory.*.log; du -sh ~/.agentmemory/logs; tail -5 ~/.agentmemory/logs/rotate.log; df -h /. Pitfalls: an absurd rotated byte count with a small resulting .gz is a bad stat reading, not real disk use; 'Terminated: 15' in rotate.log means the next 15-min run killed an in-flight cp/gzip of a huge file (add a flock guard if it recurs).

## Files
- `/Users/davec/.agentmemory/rotate-agentmemory-logs.sh`
- `/Users/davec/Library/LaunchAgents/com.davec.agentmemory-logrotate.plist`
- `/Users/davec/Library/LaunchAgents/com.github.agentmemory.plist`
