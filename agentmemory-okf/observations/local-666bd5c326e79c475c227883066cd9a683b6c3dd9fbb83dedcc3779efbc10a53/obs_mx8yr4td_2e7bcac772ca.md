---
type: Error
title: Search for "Unable to update tracks" timed out
description: Recursive grep across all Nextcloud apps exceeded 180s timeout
resource: agentmemory://observation/obs_mx8yr4td_2e7bcac772ca
tags: ["Nextcloud music app", "timeout", "grep search", "error"]
timestamp: 2026-12-04T12:32:09.505738+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 3
confidence: 1
---
# Summary

A combined ls and recursive grep command was run to find the source of an "Unable to update tracks" message in Nextcloud. The directory listing succeeded, but the grep across all apps timed out. The search should be narrowed to the music app specifically.

## Facts
- Command listed apps in /Volumes/www/nextcloud/apps including "music" app
- Grep searched for "Unable to update tracks" in *.php files across all apps
- Command timed out after 180 seconds (exit code 124)
- The ls portion completed successfully before timeout

## Concepts
- Nextcloud music app
- timeout
- grep search

## Files
- `/Volumes/www/nextcloud/apps`

_Importance: 3 · Confidence: 1_
