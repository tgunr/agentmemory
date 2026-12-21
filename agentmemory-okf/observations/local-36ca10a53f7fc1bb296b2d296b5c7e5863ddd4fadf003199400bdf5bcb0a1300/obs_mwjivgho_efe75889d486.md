---
type: FileRead
title: Read health records PDF chunk containing lab results
description: Extracted lines 2000-2127 from Dave Carlton's health records PDF
resource: agentmemory://observation/obs_mwjivgho_efe75889d486
tags: ["health records", "lab results extraction", "PDF parsing", "medical data", "fileread"]
timestamp: 2026-11-16T17:13:22.985983+00:00
source: agentmemory
session_id: local-36ca10a53f7fc1bb296b2d296b5c7e5863ddd4fadf003199400bdf5bcb0a1300
importance: 2
confidence: 1
---
# Summary

Read a chunk of a health records PDF attachment containing structured lab test results spanning multiple dates from 2019 to 2020. The data includes urinalysis, blood chemistry, complete blood count with differential, and toxicology/drug screening results, with several values flagged as out of range (platelets, RDW-SD, urine RBC/WBC). This appears to be part of a larger medical record extraction or processing workflow.

## Facts
- File path: /Users/davec/.hermes/attachments/Health Records - Dave Carlton - 2026-11-16 at 11.11.17.pdf
- Read offset: 2000, limit: 1800
- Content includes urinalysis results (ketones negative, mucus few, nitrite negative, protein 20.0 mg/dL)
- Lab results from Aug 19, 2020 include urine RBC/HPF 3.0 (out of range), urine WBC/HPF 2.0 (out of range), WBC 6.4, eGFR 141.3 mL/min/1.73m^2
- Lab results from Nov 8, 2019 include comprehensive drug screen (all negative/not detected) and urine creatinine 57.5 mg/dL
- Lab results from May 31, 2019 include occult blood (FIT) negative
- Lab results from Apr 11, 2019 include comprehensive metabolic panel, CBC with differential, and drug screen; PLT 117.0 (out of range), RDW-SD 45.1 fL (out of range)
- Document is page 81-85 of 140, marked as "HealthPage"

## Concepts
- health records
- lab results extraction
- PDF parsing
- medical data

## Files
- `/Users/davec/.hermes/attachments/Health Records - Dave Carlton - 2026-11-16 at 11.11.17.pdf`

_Importance: 2 · Confidence: 1_
