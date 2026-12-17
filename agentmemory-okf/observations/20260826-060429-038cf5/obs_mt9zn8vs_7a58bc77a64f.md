---
type: discovery
title: Investigate FAA TFR API and GeoServer endpoints
description: Testing availability of tfrapi and GeoServer WFS services
resource: agentmemory://observation/obs_mt9zn8vs_7a58bc77a64f
tags: ["WFS (Web Feature Service)", "GeoJSON", "TFR (Temporary Flight Restriction)", "REST API 404 error", "GIS spatial data", "discovery"]
timestamp: 2026-08-26T11:06:04.593984+00:00
source: agentmemory
session_id: 20260826_060429_038cf5
importance: 5
confidence: 1
---
# Summary

The user attempted to probe FAA Temporary Flight Restriction (TFR) APIs. While the RESTful tfrapi paths are currently unavailable (404), the GeoServer WFS service provides valid spatial data for TFR locations.

## Facts
- Base tfrapi/ endpoints return 404 Not Found.
- Specific tfrapi/tfr/6_7592 endpoint returns 404 Not Found.
- GeoServer WFS endpoint (TFR:V_TFR_LOC) is functional and returns GeoJSON data.
- GeoJSON data includes NOTAM_KEY, CNS_LOCATION_ID, and geometry polygons.

## Concepts
- WFS (Web Feature Service)
- GeoJSON
- TFR (Temporary Flight Restriction)
- REST API 404 error
- GIS spatial data

## Files
- `https://tfr.faa.gov/tfrapi/`
- `https://tfr.faa.gov/geoserver/TFR/ows`

_Importance: 5 · Confidence: 1_
