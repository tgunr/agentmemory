---
type: CommandRun
title: SSH inspection of webserver and panel manifest on 10.1.2.1
description: Remote command via task sa-2-0321eb86, 454ms duration
resource: agentmemory://observation/obs_mx90mnri_faf7bdae1fbd
tags: ["SSH remote execution", "Apache virtual hosts", "JSON manifest", "webcache panel", "DXF", "commandrun"]
timestamp: 2026-12-04T13:24:40.014081+00:00
source: agentmemory
session_id: 20261204_072418_cc85d5
importance: 5
confidence: 1
---
# Summary

A remote inspection command ran over SSH to 10.1.2.1, dumping the Art_Nouveau category from the PanelWebcache manifest, listing Apache virtual hosts, and checking the source directory and PHP version. The result confirms the webserver hosts multiple name-based vhosts on ports 80 and 443 and that the panel serves DXF design files with generated thumbnails.

## Facts
- Command executed over SSH as root@10.1.2.1 with tool_call_id call_i02kTa1qw29mBwD7JulTxG6Y
- manifest.json first category is "Art_Nouveau" with 3 DXF designs: 1149, 24, 9
- Design thumbs at /panels/thumbs/Art_Nouveau/, downloads at /panels/source/Art_Nouveau/
- Apache serves name-based vhosts on *:80 and *:443 including carltoncreation.com, polymicro.net, pve.polymicro.net, ollama.polymicro.net, pihole, plex.polymicro.net, and others
- Apache ServerName not set globally; falls back to 10.1.2.1 with AH00558 warning

## Concepts
- SSH remote execution
- Apache virtual hosts
- JSON manifest
- webcache panel
- DXF

## Files
- `/beta/design/PanelWebcache/manifest.json`
- `/etc/apache2/sites-enabled/`

_Importance: 5 · Confidence: 1_
