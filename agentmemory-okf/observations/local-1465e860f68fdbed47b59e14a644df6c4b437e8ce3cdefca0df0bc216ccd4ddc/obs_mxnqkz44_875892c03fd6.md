---
type: CommandRun
title: Check PHP installation path
description: Attempting to locate PHP binary in standard directories
resource: agentmemory://observation/obs_mxnqkz44_875892c03fd6
tags: ["PHP installation", "system paths", "binary location", "commandrun"]
timestamp: 2026-12-14T20:39:57.892437+00:00
source: agentmemory
session_id: local-1465e860f68fdbed47b59e14a644df6c4b437e8ce3cdefca0df0bc216ccd4ddc
importance: 3
confidence: 1
---
# Summary

The user attempted to locate the PHP binary by searching common system directories. The command failed to find PHP in /usr/bin or /usr/sbin, indicating PHP may be installed in a non-standard location or not installed at all.

## Facts
- /usr/bin/php is not present
- /usr/sbin/php is not present
- The environment uses /opt/homebrew/bin/bash

## Concepts
- PHP installation
- system paths
- binary location

_Importance: 3 · Confidence: 1_
