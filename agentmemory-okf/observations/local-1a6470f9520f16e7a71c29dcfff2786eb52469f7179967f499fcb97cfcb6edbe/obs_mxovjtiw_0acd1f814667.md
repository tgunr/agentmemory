---
type: FileRead
title: Read AGENTS.md identity and system specs
description: Inspecting workspace agent identity and hardware configuration
resource: agentmemory://observation/obs_mxovjtiw_0acd1f814667
tags: ["Proxmox VE", "ZFS storage", "Debian bookworm", "hypervisor", "fileread"]
timestamp: 2026-12-15T15:46:48.248650+00:00
source: agentmemory
session_id: local-1a6470f9520f16e7a71c29dcfff2786eb52469f7179967f499fcb97cfcb6edbe
importance: 5
confidence: 1
---
# Summary

The agent read the AGENTS.md file to understand its own identity and hardware specifications. This confirms the environment is a Proxmox VE hypervisor running on Debian 12.

## Facts
- Role: Proxmox VE hypervisor and ZFS storage server.
- Hardware: Intel Xeon E5-2683 v3, 56 threads, 204 GB RAM.
- OS: Debian 12 (bookworm) with kernel 6.8.12-2-pve.
- Proxmox Version: 8.2.7.
- Hostname: pve.

## Concepts
- Proxmox VE
- ZFS storage
- Debian bookworm
- hypervisor

## Files
- `/Users/davec/.hermes/profiles/systems/workspace/pveroot/AGENTS.md`

_Importance: 5 · Confidence: 1_
