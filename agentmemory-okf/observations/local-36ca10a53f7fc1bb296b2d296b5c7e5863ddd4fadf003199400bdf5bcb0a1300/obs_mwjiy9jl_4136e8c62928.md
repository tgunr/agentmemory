---
type: discovery
title: Skill Discovery: va-health-care
description: Documentation for VA health record parsing and coverage analysis
resource: agentmemory://observation/obs_mwjiy9jl_4136e8c62928
tags: ["VA health records", "Blue Button PDF parsing", "clinical candidacy", "medical data extraction", "va-health-care", "discovery"]
timestamp: 2026-11-16T17:15:33.873977+00:00
source: agentmemory
session_id: local-36ca10a53f7fc1bb296b2d296b5c7e5863ddd4fadf003199400bdf5bcb0a1300
importance: 5
confidence: 1
---
# Summary

The agent retrieved the definition and operational guidelines for the `va-health-care` skill. This skill provides specific protocols for parsing complex VA medical PDF exports and determining clinical candidacy or coverage.

## Facts
- The skill is used for reading VA health records (Blue Button PDFs) and checking coverage/candidacy.
- PDFs should be read using `read_file` with offset/limit rather than `search_files` as the latter cannot read binary PDF content.
- VA exports have a specific section order: Clinical Notes, Vitals, Conditions, Immunizations, Lab Results, Medication Records, and Procedures.
- Critical extraction pitfall: Blood pressure is often exported in reverse (diastolic/systolic).
- `OUT OF RANGE` flags are detached from the test name and must be re-associated by block position.
- The export does not contain visual acuity, refraction, or imaging-report text; these must be requested separately.

## Concepts
- VA health records
- Blue Button PDF parsing
- clinical candidacy
- medical data extraction
- va-health-care

## Files
- `va-health-care`

_Importance: 5 · Confidence: 1_
