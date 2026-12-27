---
type: CommandRun
title: Hermes app SSH connection failure to 192.168.88.128
description: SOM screen capture of Hermes gateway interface
resource: agentmemory://observation/obs_mtdak2jh_49d706744fda
tags: ["SSH connection", "gateway management", "Hermes app", "SOM mode screen capture", "commandrun"]
timestamp: 2026-08-28T18:34:50.714880+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A screen capture of the Hermes application revealed an SSH connection failure to davec@192.168.88.128, with a notification stating "Could not connect to pro." The app's gateway menu shows registered gateways including "This device," "pro," and "pve," with a "Manage gateways…" option available. This indicates the user was attempting to connect to a remote host named "pro" at IP 192.168.88.128 via SSH but the connection failed.

## Facts
- Hermes app captured in SOM mode, resolution 1456x1137, window title "Hermes"
- Notification error: Could not reach davec@192.168.88.128 over SSH; check host, port, and network
- Secondary notification: Could not connect to pro
- Registered gateways menu lists: This device, pro, pve
- "Manage gateways…" menu item is available in the gateway menu
- macOS menu bar shows Apple, 3Dconnexion, Amazon, App Store, and other items

## Concepts
- SSH connection
- gateway management
- Hermes app
- SOM mode screen capture

_Importance: 4 · Confidence: 1_
