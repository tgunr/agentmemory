---
type: discovery
title: Skill: samba-mount-access documentation
description: Viewed skill for Samba mount access constraints on macOS Hermes agent
resource: agentmemory://observation/obs_mwa6xfld_cfaec21637f1
tags: ["Samba mount access", "TCC sandbox write block", "macOS filesystem", "SSH backend native filesystem mutation", "discovery"]
timestamp: 2026-11-10T04:29:04.173808+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

Viewed the samba-mount-access skill document which describes when and how to handle Samba mount write failures on macOS. Key insight: the Hermes SSH backend is TCC-blocked from writing to Samba mounts, but direct SSH to the serving host (e.g. pve.local) allows native filesystem mutation and is dramatically faster. The document distinguishes four independent volumes and warns not to conflate /Volumes/projects with /Volumes/davec.

## Facts
- Skill name: samba-mount-access, version 1.0.0, author: hermes-curator
- Tags: samba, mount, macos, filesystem, tcc, ssh-backend, volumes
- Related skills: macos-computer-use, project-workspace-setup
- Four independent volumes: /Volumes/work (local SSD), /Volumes/davec (Samba home share), /Volumes/projects (Samba project share), /Volumes/AI (Samba //davec@SAMBA/ai)
- SSH terminal backend cannot write to Samba mounts (TCC sandbox EPERM), reads work fine; genuine share-perm denial shows EACCES
- Preferred fix: SSH to share's backing host (e.g. pve.local) and mutate native filesystem directly, bypassing Samba and TCC
- Direct rsync from SSH backend into /Volumes/AI/cache/huggingface/hub/ has succeeded, so not blanket-TCC-blocked
- Samba rm -rf quirks: resource-fork /._ entries, EISDIR-on-symlink; 399MB dir delete hung 180s over mount, completed in seconds via ssh

## Concepts
- Samba mount access
- TCC sandbox write block
- macOS filesystem
- SSH backend native filesystem mutation

## Files
- `skill:samba-mount-access`

_Importance: 5 · Confidence: 1_
