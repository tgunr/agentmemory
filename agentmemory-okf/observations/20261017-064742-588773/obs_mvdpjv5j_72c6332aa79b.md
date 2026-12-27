---
type: CommandRun
title: ZFS dataset hierarchy for alpha and beta on pve.root
description: Remote SSH inventory of recursive ZFS dataset names; exit code 0
resource: agentmemory://observation/obs_mvdpjv5j_72c6332aa79b
tags: ["ZFS dataset hierarchy", "recursive ZFS listing", "SSH remote command", "ZFS snapshot clone naming", "commandrun"]
timestamp: 2026-10-18T10:54:00.053221+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 3
confidence: 1
---
# Summary

A remote SSH command listed recursive ZFS dataset names under alpha and beta on pve.root. The output shows media and application data under alpha, while beta contains AI/ollama, clone/snapshot, design, OS, and backup-related datasets. This inventory can inform backup, migration, or storage layout decisions.

## Facts
- Ran from workdir /Users/davec/.hermes/profiles/systems/workspace/pveroot via terminal using ssh pve.root to list ZFS datasets with zfs list -o name -H -r for alpha and beta.
- Command exited 0 with no error output.
- Alpha datasets include alpha, applications, clones, cloud, data, data/agentmemory, data/atuin, data/docmost, data/open-webui, data/qdrant, developer, documentation, drop, dropbox, imovie, itunes, media, media/audiobooks, media/books, media/downloads, media/homevideo, media/itunes, media/movies, media/music, media/photoprism, media/pictures, media/plex, media/tv, media/videos, and multimedia.
- Beta datasets include beta, 3cl, 3cl/3d, 3cl/cnc, 3cl/design, 3cl/laser, ai, ai/archive-servers-legacy, ai/data, ai/data/open-notebook, ai/ollama, clone, clone/02-02, clone/cnc-syncoid_pve_2025-10-16:20:44:10-GMT00:00, design, dmg, duplicati, osx, save, and windows.

## Concepts
- ZFS dataset hierarchy
- recursive ZFS listing
- SSH remote command
- ZFS snapshot clone naming

_Importance: 3 · Confidence: 1_
