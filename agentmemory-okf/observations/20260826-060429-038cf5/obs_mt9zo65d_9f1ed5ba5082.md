---
type: CommandRun
title: FAA TFR WFS query returns non-JSON; DescribeFeatureType succeeds
description: Debugging CQL_FILTER GeoServer query against tfr.faa.gov
resource: agentmemory://observation/obs_mt9zo65d_9f1ed5ba5082
tags: ["WFS GetFeature", "GeoServer CQL_FILTER", "DescribeFeatureType", "FAA TFR data", "GeoJSON parsing", "curl pipe to python3", "commandrun"]
timestamp: 2026-08-26T11:06:47.708084+00:00
source: agentmemory
session_id: 20260826_060429_038cf5
importance: 5
confidence: 1
---
# Summary

The agent attempted to query the FAA TFR GeoServer WFS layer V_TFR_LOC for a specific NOTAM key (6/7592) as GeoJSON, but the response was not JSON, so parsing failed. A follow-up DescribeFeatureType call confirmed the layer exists and revealed its schema, indicating the issue is likely the outputFormat support, CQL filter syntax (slash in value), or an error document being returned instead of GeoJSON.

## Facts
- GetFeature request with CQL_FILTER=NOTAM_KEY LIKE '%6/7592%' and outputFormat=application/json returned no parseable JSON ("Expecting value: line 1 column 1 (char 0)")
- DescribeFeatureType for TFR:V_TFR_LOC succeeded, returning an XML schema (xsd) with targetNamespace "tfr"
- V_TFR_LOCType extends gml:AbstractFeatureType with fields SHAPE (geometry), GID (decimal), CNS_LOCATION_ID (string), and more
- Request was piped through python3 -m json.tool and flagged by security scan for "Pipe to interpreter" and schemeless URL; auto-approved
- WFS version used: 1.1.0; endpoint https://tfr.faa.gov/geoserver/TFR/ows

## Concepts
- WFS GetFeature
- GeoServer CQL_FILTER
- DescribeFeatureType
- FAA TFR data
- GeoJSON parsing
- curl pipe to python3

_Importance: 5 · Confidence: 1_
