---
type: CommandRun
title: Fetched FAA TFR geometry for NOTAM_KEY 6/7592-1-FDC-F via GeoServer WFS
description: Houston, TX VIP TFR — four polygon features returned, output saved to /tmp/tfr_7592.json
resource: agentmemory://observation/obs_mt9zoyqz_6a705772da13
tags: ["FAA TFR data", "GeoServer WFS", "OGC Web Feature Service", "CQL_FILTER", "GeoJSON polygon centroids", "VIP temporary flight restriction", "commandrun"]
timestamp: 2026-08-26T11:07:24.777094+00:00
source: agentmemory
session_id: 20260826_060429_038cf5
importance: 4
confidence: 1
---
# Summary

Queried the FAA TFR GeoServer WFS layer V_TFR_LOC for a single NOTAM key and parsed the resulting GeoJSON to inspect metadata and geometry. The query returned four features for the same VIP TFR in Houston, TX (ZHU), forming two distinct geographic areas each with two polygon resolutions, which matters for downstream map rendering or centroid-based lookup where duplicates must be deduplicated by geometry/polygon role.

## Facts
- Endpoint: https://tfr.faa.gov/geoserver/TFR/ows (GeoServer), WFS version 1.1.0, typeName TFR:V_TFR_LOC, outputFormat application/json
- Query used CQL_FILTER=NOTAM_KEY='6/7592-1-FDC-F' with -G and --data-urlencode; curl invoked with a browser User-Agent header
- Response saved to /tmp/tfr_7592.json; python3 script parsed features and computed polygon centroids from geometry.coordinates[0]
- TITLE: "Houston, TX, Thursday, August 27, 2026 through Friday, August 28, 2026 Local"
- STATE: TX; LEGAL: VIP; CNS_LOCATION_ID: ZHU; LAST_MODIFICATION_DATETIME: 202608242142
- Four features returned (duplicate NOTAM_KEY, differing geometry): centers (-95.1324, 29.5874) 37 pts; (-95.4665, 29.7430) 73 pts; (-95.4638, 29.7435) 37 pts; (-95.1351, 29.5869) 73 pts
- Centers cluster into two locations (east ~-95.13 and west ~-95.46), each represented by a 37-point and a 73-point polygon
- Command exited with code 0

## Concepts
- FAA TFR data
- GeoServer WFS
- OGC Web Feature Service
- CQL_FILTER
- GeoJSON polygon centroids
- VIP temporary flight restriction

## Files
- `/tmp/tfr_7592.json`

_Importance: 4 · Confidence: 1_
