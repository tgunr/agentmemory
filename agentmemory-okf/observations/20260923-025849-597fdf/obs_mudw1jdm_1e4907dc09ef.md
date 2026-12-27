---
type: Search
title: BOP federal inmate locator API documentation search
description: web_search for BOP inmate locator released inmates API
resource: agentmemory://observation/obs_mudw1jdm_1e4907dc09ef
tags: ["BOP inmate locator API", "federal inmate records", "release date lookup", "search"]
timestamp: 2026-09-23T09:15:59.959311+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

Search returned documentation on the BOP inmate locator endpoint and official site details. The endpoint supports JSON queries by inmate number with fields covering identity, facility, and projected/actual release dates. Records span 1982-present with noted caveats about First Step Act sentence recalculations and possible stale release dates.

## Facts
- Endpoint: http://www.bop.gov/PublicInfo/execute/inmateloc with output=json parameter
- Supports inmate number search via inmateNumType (e.g., IRN) and inmateNum params
- JSON response includes nameLast, nameFirst, nameMiddle, sex, race, age, inmateNum, releaseCode, faclCode, faclName, faclType, projRelDate, actRelDate, suffix
- Response also includes Captcha boolean, Messages object, FormToken string
- Official locator at https://www.bop.gov/inmateloc/ covers federal inmates incarcerated 1982 to present
- Records include inmates released after 1982; pre-1982 records being transferred to NARA
- Released or "Not in BOP Custody" status means no longer in BOP custody, may be in other custody/parole/supervised release

## Concepts
- BOP inmate locator API
- federal inmate records
- release date lookup

_Importance: 4 · Confidence: 1_
