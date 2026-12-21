---
type: CommandRun
title: Counted shared Hermes skills on pve (10.1.2.1): 8 hits
description: SSH to davec@10.1.2.1 ran hermes skills list and grepped for cnc-cam, vectric, research, creative
resource: agentmemory://observation/obs_mu745v6w_3dec96ab8cc9
tags: ["Hermes skills", "SSH BatchMode", "pve host", "shared skill discovery", "Proxmox networking", "commandrun"]
timestamp: 2026-09-18T15:28:55.588638+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 3
confidence: 1
---
# Summary

Verified that the remote Proxmox host pve (10.1.2.1) exposes shared Hermes skills: 8 entries match cnc-cam, vectric, research, or creative. SSH key-based BatchMode login works, and the host serves multiple networks including a Podman bridge (10.88.0.1/16).

## Facts
- Command: ssh -o BatchMode=yes davec@10.1.2.1 'bash -lc "hermes skills list 2>/dev/null | grep -ciE \"cnc-cam|vectric|research|creative\""'
- Result: 8 matching entries (case-insensitive) on the pve host
- Exit code 0; output also included pve login banner showing interfaces: lo, eno1 192.168.88.2/24, eno2 10.1.2.1/24, eno3 10.1.3.1/24, vmbr0 10.1.1.1/24, podman0 10.88.0.1/16
- DISPLAY: localhost:10.0 and "User startup complete" appeared in login output
- BatchMode=yes succeeded, confirming non-interactive SSH key access to davec@10.1.2.1

## Concepts
- Hermes skills
- SSH BatchMode
- pve host
- shared skill discovery
- Proxmox networking

_Importance: 3 · Confidence: 1_
