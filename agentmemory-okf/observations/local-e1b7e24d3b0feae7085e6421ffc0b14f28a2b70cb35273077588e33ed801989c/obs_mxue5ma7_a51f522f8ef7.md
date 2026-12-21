---
type: FileRead
title: MacBook Pro port and display fact sheet read
description: read_file on kanban attachment macbook-pro-port-factsheet.md
resource: agentmemory://observation/obs_mxue5ma7_a51f522f8ef7
tags: ["MacBook Pro", "Thunderbolt 5", "DisplayPort 2.1", "external display support", "kanban attachment", "fileread"]
timestamp: 2026-12-19T12:26:29.263263+00:00
source: agentmemory
session_id: local-e1b7e24d3b0feae7085e6421ffc0b14f28a2b70cb35273077588e33ed801989c
importance: 3
confidence: 1
---
# Summary

A post_tool_call hook captured the output of a read_file operation that retrieved a kanban attachment containing a detailed MacBook Pro port/display fact sheet. The document identifies a 16-inch MacBook Pro with M5 Pro (2026 PROLED XDR generation) from session history and Apple Store order corroboration, lists built-in ports including 3× Thunderbolt 5 and no USB-A/Ethernet, documents up to three external displays with resolutions up to 8K@60 Hz, and specifies 140 W charging via MagSafe 3 or USB-C PD. It also records explicit assumptions such as a likely INNOCN monitor and an inferred HDMI version string.

## Facts
- Tool read_file returned status ok, duration 1917 ms, task_id 5004d2ca-4de1-4028-b7d8-8279166f2f52
- File path: /home/davec/.hermes/kanban/attachments/t_056e2400/macbook-pro-port-factsheet.md
- Identified machine: MacBook Pro 16-inch, Apple M5 Pro, 24 GB unified memory, 2 TB SSD, Space Black, nano-texture glass; introduced 2026 (PROLED XDR generation)
- CPU: 18-core (6 super cores + 12 performance cores); GPU: 20-core; Neural Engine: 16-core
- Built-in ports: 3× Thunderbolt 5 (USB-C), 1× HDMI, 1× MagSafe 3, 1× SDXC card slot, 1× 3.5 mm headphone jack; Wi-Fi 7 (Apple N1), Bluetooth 6; no built-in Ethernet, no USB-A
- Thunderbolt 5 supports up to 120 Gb/s, USB4 up to 120 Gb/s, charging, DisplayPort; native DisplayPort 2.1 over USB-C
- Display support: up to three external displays over Thunderbolt/HDMI; up to 6K@60 Hz or 4K@144 Hz on three displays, or 8K@60 Hz / 5K@120 Hz / 4K@240 Hz on one display plus 5K@120 Hz / 4K@200 Hz on a second
- Three external displays can run from a single Thunderbolt port; built-in display stays at full native resolution simultaneously
- Charging: 140 W USB-C Power Adapter + MagSafe 3 cable; charges via MagSafe 3 or any USB-C PD port; minimum recommended 94 W; fast-charge with 140 W or higher
- Explicit gaps: monitor brand likely INNOCN (not Innicon); exact model number needed to choose HDMI vs DisplayPort vs USB-C; HDMI version string inferred as HDMI 2.1-class, not quoted

## Concepts
- MacBook Pro
- Thunderbolt 5
- DisplayPort 2.1
- external display support
- kanban attachment

## Files
- `/home/davec/.hermes/kanban/attachments/t_056e2400/macbook-pro-port-factsheet.md`

_Importance: 3 · Confidence: 1_
