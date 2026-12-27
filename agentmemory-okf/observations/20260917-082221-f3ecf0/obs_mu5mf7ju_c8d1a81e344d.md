---
type: Observation
title: Vision analysis of NXOWLD AC Power Meter showing 7.8166 kWh
description: Electric meter image analyzed via vision_analyze tool
resource: agentmemory://observation/obs_mu5mf7ju_c8d1a81e344d
tags: ["electric meter reading", "NXOWLD AC Power Meter", "kWh conversion", "power meter display", "vision analysis", "observation"]
timestamp: 2026-09-17T14:24:32.247472+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

A vision_analyze tool was used to extract exact numbers from an electric meter image. The NXOWLD AC Power Meter displays six values including voltage, current, power, frequency, cumulative energy (7816.6 Wh = 7.8166 kWh), and power factor. Two readings likely have decimal point display issues: current shows 1192 (likely 1.192 A) and frequency shows 600.0 Hz (likely 60.00 Hz).

## Facts
- Device is an NXOWLD AC Power Meter mounted on a wooden block with a blue NEMA 14-50 plug
- Meter specs: 40V-300V voltage range, 0-50A current range
- Voltage reading: 246.9 V
- Current reading: 1192 (likely 1.192 A due to faint/missing decimal)
- Power reading: 289.16 W
- Frequency reading: 600.0 Hz (likely 60.00 Hz display glitch)
- Energy reading: 7816.6 Wh, equivalent to 7.8166 kWh
- Power factor reading: 0.98 PF
- Image was downscaled from 4284x5712 to 1071x1428; coordinates multiplied by 4.00 for original mapping
- Image file path: /Users/davec/.hermes/images/upload_20260917_092259_1.png

## Concepts
- electric meter reading
- NXOWLD AC Power Meter
- kWh conversion
- power meter display
- vision analysis

## Files
- `/Users/davec/.hermes/images/upload_20260917_092259_1.png`

_Importance: 5 · Confidence: 1_
