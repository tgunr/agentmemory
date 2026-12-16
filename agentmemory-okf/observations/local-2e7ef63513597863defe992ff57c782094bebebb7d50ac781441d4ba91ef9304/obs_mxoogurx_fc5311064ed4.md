---
type: CommandRun
title: Archive existing site directories
description: Renaming production and rehearsal directories to superseded versions
resource: agentmemory://observation/obs_mxoogurx_fc5311064ed4
tags: ["directory archiving", "filesystem management", "backup strategy", "commandrun"]
timestamp: 2026-12-15T12:28:32.589324+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The agent performed a bulk rename of several directories and a PHP file to create backups/superseded versions. This appears to be a preparation step before deploying new site versions or performing a major cleanup.

## Facts
- Moved 'site' to '_superseded-site-pristine'
- Moved 'site2' to '_superseded-site2-rehearsal'
- Moved 'site2-pristine' to '_superseded-site2-pristine'
- Moved 'live' to '_superseded-live-pristine'
- Moved 'check-admin-lib.php' to '_superseded-check-admin-lib.php'

## Concepts
- directory archiving
- filesystem management
- backup strategy

## Files
- `site`
- `site2`
- `site2-pristine`
- `live`
- `check-admin-lib.php`

_Importance: 5 · Confidence: 1_
