---
type: CommandRun
title: FAA TFR GeoServer WFS: exact NOTAM_KEY filter returns one polygon feature
description: Queried TFR:V_TFR_LOC layer with CQL_FILTER and enumerated available WFS layers
resource: agentmemory://observation/obs_mt9zol8j_1ef49f5e25b9
tags: ["FAA TFR GeoServer WFS", "WFS GetFeature", "CQL_FILTER", "GeoJSON FeatureCollection", "GetCapabilities layer enumeration", "NOTAM key filtering", "airspace polygon geometry", "commandrun"]
timestamp: 2026-08-26T11:07:07.262424+00:00
source: agentmemory
session_id: 20260826_060429_038cf5
importance: 5
confidence: 1
---
# Summary

Verified that the FAA TFR GeoServer WFS layer TFR:V_TFR_LOC can be filtered precisely by the full NOTAM key (e.g. 6/7592-1-FDC-F), returning a single polygon GeoJSON feature rather than the whole dataset. Capabilities enumeration confirmed the layer set available for related geometry (airport, boundary, center, navaid) needed to build TFR airspace shapes.

## Facts
- Endpoint: https://tfr.faa.gov/geoserver/TFR/ows (GeoServer WFS, version 1.1.0, request=GetFeature)
- Query used typeName=TFR:V_TFR_LOC, outputFormat=application/json, CQL_FILTER=NOTAM_KEY='6/7592-1-FDC-F'
- Filtered result was a single FeatureCollection entry: id "V_TFR_LOC.6/7592", geometry type Polygon (coordinates around -95.3 to -94.9 lon, 29.42 to 29.67 lat, i.e. Houston TX area)
- NOTAM_KEY filter matched although the feature id shows only the numeric prefix "6/7592" — full key value "6/7592-1-FDC-F" is stored in the attribute
- Available TFR WFS layers from GetCapabilities: TFR:airport, TFR:boundary, TFR:center, TFR:navaid, TFR:V_TFR_LOC
- Requests required a browser User-Agent header ("Mozilla/5.0") and -G for proper URL encoding of --data-urlencode params
- Command was auto-approved despite a HIGH security flag for curl piped to python3 (pipe-to-interpreter)

## Concepts
- FAA TFR GeoServer WFS
- WFS GetFeature
- CQL_FILTER
- GeoJSON FeatureCollection
- GetCapabilities layer enumeration
- NOTAM key filtering
- airspace polygon geometry

## Files
- `https://tfr.faa.gov/geoserver/TFR/ows`

_Importance: 5 · Confidence: 1_
