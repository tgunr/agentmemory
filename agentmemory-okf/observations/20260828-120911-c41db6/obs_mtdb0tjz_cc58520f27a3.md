---
type: CommandRun
title: Hermes desktop processes and SSH mux socket inspection
description: Checked running Hermes.app binaries and active hermes-ssh multiplex sockets on macOS
resource: agentmemory://observation/obs_mtdb0tjz_cc58520f27a3
tags: ["SSH multiplexing", "mux socket", "Hermes.app", "macOS process inspection", "commandrun"]
timestamp: 2026-08-28T18:47:52.221547+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The command inspected Hermes desktop processes and SSH multiplexing sockets on macOS. No Hermes.app binary processes were running, but an active hermes-ssh mux socket was found with two SSH master processes multiplexing through it, indicating an active SSH connection session.

## Facts
- No Hermes.app MacOS/Hermes binary processes were found running
- A live hermes-ssh mux socket exists at /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-ssh/4f65357d40288770.sock
- Two SSH master processes (PIDs 388 and 74040) are connected to the mux socket 4f65357d40288770.sock
- The socket directory is owned by user davec with drwxr-xr-x permissions

## Concepts
- SSH multiplexing
- mux socket
- Hermes.app
- macOS process inspection

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-ssh/4f65357d40288770.sock`

_Importance: 5 · Confidence: 1_
