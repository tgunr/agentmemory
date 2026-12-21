---
type: CommandRun
title: Inspect ~/sources symlink, ZFS mounts on alpha, SSH host config
description: Terminal reconnaissance of storage layout and SSH hosts
resource: agentmemory://observation/obs_mxuupsg0_63df4e848d65
tags: ["ZFS datasets and mount points", "ZFS case sensitivity options", "symlinked source directory", "SSH config host aliases", "storage layout reconnaissance", "commandrun"]
timestamp: 2026-12-19T20:10:04.224955+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

Ran a combined ls/mount/ssh-config inspection to map the local source tree and ZFS storage layout. Confirmed ~/sources resolves to /alpha/sources on the "alpha" ZFS pool, with an extensive set of case-sensitive and case-insensitive datasets for services (mysql, plex, open-webui, qdrant, docmost, agentmemory) and media. This establishes the filesystem topology and relevant paths before performing edits or deployments.

## Facts
- ~/sources (/home/davec/sources) is a symlink to /alpha/sources
- zfs pool "alpha" mounted at /alpha (rw,noatime,xattr,posixacl,casesensitive)
- Many ZFS datasets mounted under /alpha: www (/var/www), data/mysql (/var/lib/mysql), vz (/var/lib/vz), clones, dropbox, documentation, octoprint, utm, imovie, cloud, developer, multimedia, data, sources, sites, repository, music, itunes, work, media, photo, drop, plexmediaserver
- Case-sensitivity varies per dataset: casesensitive, caseinsensitive (e.g. data, work, media, photoprism, downloads), casemixed (cloud)
- tank/alpha/media/{photoprism,downloads} mounted on /tank/alpha/media/... with noacl,caseinsensitive
- Nested datasets include /alpha/data/{open-webui,agentmemory,qdrant,atuin,docmost,kb}, /alpha/media/{books,movies,tv,itunes,downloads,photoprism}, /alpha/sites/cc
- SSH host grep for name matching mac|mini|pro output was truncated/not shown
- Command took 129 ms, status ok, no error

## Concepts
- ZFS datasets and mount points
- ZFS case sensitivity options
- symlinked source directory
- SSH config host aliases
- storage layout reconnaissance

## Files
- `/home/davec/sources`
- `/alpha/sources`
- `~/.ssh/config`

_Importance: 4 · Confidence: 1_
