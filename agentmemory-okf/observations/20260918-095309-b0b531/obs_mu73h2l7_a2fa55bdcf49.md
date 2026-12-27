---
type: CommandRun
title: SSH probe of Hermes config and mounts on 192.168.88.128
description: Verified external_dirs paths and SMB volumes on remote macOS host
resource: agentmemory://observation/obs_mu73h2l7_a2fa55bdcf49
tags: ["SSH", "SMB mount", "Hermes config", "external_dirs", "macOS Volumes", "commandrun"]
timestamp: 2026-09-18T15:09:38.777819+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 4
confidence: 1
---
# Summary

An SSH probe to 192.168.88.128 revealed that the remote host has an SMB timemachine mount but the ~/sources directory is missing. The Hermes config references two external_dirs paths, one of which (/Volumes/alpha/...) appears unmounted, suggesting the Hermes knowledge skills directory may be inaccessible on this host.

## Facts
- SSH connected via BatchMode to 192.168.88.128 as davec; ED25519 host key added to known_hosts
- Remote ~/sources does not exist on 192.168.88.128
- Active SMB mount: //davec@SAMBA._smb._tcp.local./timemachine on /Volumes/.timemachine/... (smbfs, nobrowse)
- /Volumes contents: Backups of pro, Backups of pro 1, com.apple.TimeMachine.localsnapshots, prohd
- ~/.hermes/config.yaml external_dirs lists ~/sources/hermes-knowledge/skills and /Volumes/alpha/sources/hermes-knowledge/skills
- /Volumes/alpha is not currently mounted; only prohd and timemachine appear under /Volumes

## Concepts
- SSH
- SMB mount
- Hermes config
- external_dirs
- macOS Volumes

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
