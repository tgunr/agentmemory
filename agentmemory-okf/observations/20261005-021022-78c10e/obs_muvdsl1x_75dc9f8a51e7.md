---
type: CommandRun
title: ezdxf MatplotlibBackend mpl_data inspection failed
description: Diagnostic rendering check for DXF sample 111.dxf
resource: agentmemory://observation/obs_muvdsl1x_75dc9f8a51e7
tags: ["ezdxf", "MatplotlibBackend", "DXF rendering", "matplotlib Agg", "backend introspection", "mpl_data", "commandrun"]
timestamp: 2026-10-05T15:05:00.229536+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

A diagnostic Python command tried to render a DXF sample with ezdxf's MatplotlibBackend and introspect collected drawing data. The backend did not expose the expected mpl_data attribute, so introspection failed with an AttributeError, though the process exited successfully. This suggests the backend's internal data collection API or attribute name differs from what the script expected.

## Facts
- Ran .venv/bin/python with a script using matplotlib Agg backend, ezdxf, ezdxf.addons.drawing Frontend and RenderContext, and MatplotlibBackend.
- Read /Users/davec/Desktop/DXF/Samples/111.dxf and drew its modelspace into an 8x8 matplotlib figure with axis off.
- Attempted to inspect be.mpl_data and printed backend type attributes as ['_abc_impl'].
- Inspection raised AttributeError: 'MatplotlibBackend' object has no attribute 'mpl_data'.
- Command exit code was 0 despite the inspection failure.

## Concepts
- ezdxf
- MatplotlibBackend
- DXF rendering
- matplotlib Agg
- backend introspection
- mpl_data

## Files
- `/Users/davec/Desktop/DXF/Samples/111.dxf`

_Importance: 3 · Confidence: 1_
