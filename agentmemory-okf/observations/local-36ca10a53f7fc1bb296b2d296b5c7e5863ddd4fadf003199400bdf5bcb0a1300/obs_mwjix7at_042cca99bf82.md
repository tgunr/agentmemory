---
type: file_write
title: Create VA Health Care skill and reference file
description: skill_manage created va-health-care skill and references/amd-home-monitoring.md
resource: agentmemory://observation/obs_mwjix7at_042cca99bf82
tags: ["skill creation", "VA health records", "health skill documentation", "file_write"]
timestamp: 2026-11-16T17:14:44.267629+00:00
source: agentmemory
session_id: local-36ca10a53f7fc1bb296b2d296b5c7e5863ddd4fadf003199400bdf5bcb0a1300
importance: 5
confidence: 1
---
# Summary

The skill_manage tool created the va-health-care health skill with detailed guidance for parsing VA My HealtheVet/Blue Button PDF exports, including section order, extraction pitfalls like reversed blood pressure and detached OUT OF RANGE flags, and candidacy-answering rules. A lint warning noted a missing referenced file, so a second operation wrote references/amd-home-monitoring.md to resolve it.

## Facts
- Created skill "va-health-care" in category health, version 1.0.0, author Hermes Agent, license MIT
- Skill covers VA health records parsing: PDF extraction, section order (Clinical Notes, Vitals, Conditions, Immunizations, Lab Results, Medications, Procedures), extraction pitfalls, and candidacy/coverage answers
- Lint warning flagged dangling reference to 'references/amd-home-monitoring.md' which did not exist
- Second operation successfully wrote references/amd-home-monitoring.md
- Operations applied: 2 (skill create + write file), both succeeded

## Concepts
- skill creation
- VA health records
- health skill documentation

## Files
- `references/amd-home-monitoring.md`

_Importance: 5 · Confidence: 1_
