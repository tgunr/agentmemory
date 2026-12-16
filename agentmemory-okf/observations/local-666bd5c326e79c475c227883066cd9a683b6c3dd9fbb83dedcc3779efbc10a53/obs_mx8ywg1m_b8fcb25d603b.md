---
type: CommandRun
title: Search for playlist track_ids in migrations
description: Investigating database schema for music playlist track IDs
resource: agentmemory://observation/obs_mx8ywg1m_b8fcb25d603b
tags: ["database migration", "Nextcloud music app", "PHP migrations", "schema definition", "commandrun"]
timestamp: 2026-12-04T12:36:17.338101+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 5
confidence: 1
---
# Summary

The user executed a compound terminal command to locate how playlist track IDs are stored in the Nextcloud music app migrations. The search identified a specific migration file defining a 'track_ids' column as a text field.

## Facts
- Found reference to 'track_ids' in apps/music/lib/Migration/Version010300Date20210906093000.php:139
- The column 'track_ids' is defined as 'text' type and is not null (notnull => false)
- Command searched core/Migrations and apps/music/lib/Migration for "playlist" and "track_ids|trackids"

## Concepts
- database migration
- Nextcloud music app
- PHP migrations
- schema definition

## Files
- `/Volumes/www/nextcloud/apps/music/lib/Migration/Version010300Date20210906093000.php`

_Importance: 5 · Confidence: 1_
