---
type: CommandRun
title: Backed up develop profile to tarball and verified readability
description: Created develop-profile-full.tgz under backups/develop-delete-20261001_141619
resource: agentmemory://observation/obs_mupxa19w_b550ba498e23
tags: ["profile backup", "tar archive verification", "develop profile deletion prep", "commandrun"]
timestamp: 2026-10-01T19:23:50.129792+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

A full tarball backup of the develop profile was created and verified readable before deletion. The archive is 49 MB with 9727 entries, and the backup directory already contained related project/state databases. Operation completed successfully with exit code 0.

## Facts
- Backup directory: /Users/davec/.hermes/backups/develop-delete-20261001_141619
- Source: /Users/davec/.hermes/profiles/develop
- Archive created: develop-profile-full.tgz, 49 MB
- Archive contains 9727 entries under develop/ (pending_messages, home, pairing, sandboxes, platforms, source-checks, config files)
- Verification via tar tzf succeeded; first entries listed normally
- Backup directory also holds default-projects.db (44K), develop-projects.db (44K), develop-state.db (39M)
- Command exited 0 with no errors

## Concepts
- profile backup
- tar archive verification
- develop profile deletion prep

## Files
- `/Users/davec/.hermes/backups/develop-delete-20261001_141619/develop-profile-full.tgz`
- `/Users/davec/.hermes/profiles/develop`

_Importance: 5 · Confidence: 1_
