---
type: Observation
title: Electric meter vision analysis: 23493 kWh total reading
description: vision_analyze tool extracted all visible numbers from NXQWELL AC Power Meter image
resource: agentmemory://observation/obs_mu5me9e0_cdaf71e0ce9f
tags: ["electric meter reading", "kWh monitoring", "power meter analysis", "NXQWELL AC Power Meter", "observation"]
timestamp: 2026-09-17T14:23:47.972811+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

Vision analysis of an electric meter image extracted the total kWh reading and all other visible display digits. The meter shows 23493 kWh total, with additional readings of 240.0 V, 240.0 A (suspiciously high), 5464.9 W, 600.0 Hz (erroneous), and 0.94 PF. Device specs printed on the meter are NXQWELL AC Power Meter, 40V-300V input, 0-50A current.

## Facts
- Total kWh reading: 23493 kWh (bottom left)
- Voltage: 240.0 V (top row)
- Current: 240.0 A (top row, flagged as unusually high vs 0-50A device rating)
- Power: 5464.9 W (middle row)
- Frequency: 600.0 Hz (middle row, flagged as erroneous vs standard 50/60 Hz)
- Power Factor: 0.94 PF (bottom row)
- Model: NXQWELL AC Power Meter
- Input Voltage spec: 40V-300V
- Input Current spec: 0-50A
- Image downscaled from 4284x5712 to 1071x1428; multiply coordinates by 4.00 for original mapping

## Concepts
- electric meter reading
- kWh monitoring
- power meter analysis
- NXQWELL AC Power Meter

## Files
- `/Users/davec/.hermes/images/upload_20260917_092259_3.png`

_Importance: 5 · Confidence: 1_
