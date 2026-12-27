---
type: CommandRun
title: Smoke test fails with TaxonomyError on material_family axis
description: imgtagplus fork tag CRUD smoke test
resource: agentmemory://observation/obs_muq15aul_ae4458f52692
tags: ["Python exception traceback", "tag taxonomy validation", "imgtagplus.tags.TaxonomyError", "validate_axis_key", "commandrun"]
timestamp: 2026-10-01T21:12:07.722599+00:00
source: agentmemory
session_id: 20261001_144102_5219f9
importance: 5
confidence: 1
---
# Summary

A tag CRUD smoke test script failed with a TaxonomyError when calling make_user_tag("material_family", "wood"). The validate_axis_key function rejected 'material_family' as unknown even though it appears in the expected axes list, suggesting a possible bug in axis key validation or string matching within imgtagplus/tags.py.

## Facts
- Command: .venv/bin/python /tmp/hermes-smoke-tagcrud.py in /Users/davec/Desktop/DXF/imgtagplus-fork
- Error: imgtagplus.tags.TaxonomyError: unknown axis 'material_family'; expected one of process, geometry_kind, material_family, machine_context, output_intent
- Traceback: /tmp/hermes-smoke-tagcrud.py line 30 calls make_user_tag("material_family", "wood")
- Failure point: imgtagplus/tags.py line 330 make_user_tag calls validate_axis_key(axis)
- Validation failure: imgtagplus/tags.py line 264 validate_axis_key raises TaxonomyError
- Exit code: 1

## Concepts
- Python exception traceback
- tag taxonomy validation
- imgtagplus.tags.TaxonomyError
- validate_axis_key

## Files
- `/tmp/hermes-smoke-tagcrud.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
