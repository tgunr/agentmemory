---
type: CommandRun
title: dxf-colorize regression tests for ramp, symmetrical, viridis, and solid
description: Post-tool command verification in /tmp/dxf-colorize-test
resource: agentmemory://observation/obs_mun4iort_e4c6bb4e3904
tags: ["DXF colorization", "ramp color mode", "symmetrical option", "viridis palette", "solid fill color", "AC1015 and AC1018 DXF versions", "print PNG color verification", "degenerate entity filtering", "commandrun"]
timestamp: 2026-09-29T20:23:12.615096+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

The command ran dxf-colorize regression checks covering asymmetrical ramp input, plain ramp, viridis, solid, and a non-ramp symmetrical case. The asymmetrical case returned exit 1, while the other modes completed with expected color counts and the AC1015 file was exported as AC1018 for color persistence. These results verify that the asymmetrical failure is real and that --symmetrical is ignored for non-ramp solid mode without regressing other modes.

## Facts
- dxf-colorize asym_test.dxf --mode ramp --symmetrical --outdir /tmp/dxf-colorize-test exited with code 1.
- Plain ramp on /Users/davec/Desktop/DXF/Document.dxf reported 115 shapes (110 fillable) -> 98 distinct colors (mode: ramp), and print PNG verification reported 1999 distinct fill colors (OK).
- Plain ramp on /Volumes/davec/3cl/design/monsterypodkladki.dxf reported 2218 shapes (0 fillable) -> 228 distinct colors (mode: ramp).
- monsterypodkladki.dxf was detected as AC1015 (R2000 or older); the tool noted it exported the colorized DXF as AC1018 (R2004) so true colors persist and tinted 352 short/degenerate entities skipped by shape analysis.
- Viridis on Document.dxf produced 115 shapes (110 fillable) -> 98 distinct colors (mode: viridis).
- Solid on Document.dxf with color #00E5FF produced 115 shapes (110 fillable) -> 1 distinct color (mode: solid).
- --symmetrical on sym_test.dxf with non-ramp solid mode and color #FF3355 was ignored; output was 18 shapes (18 fillable) -> 1 distinct color (mode: solid).

## Concepts
- DXF colorization
- ramp color mode
- symmetrical option
- viridis palette
- solid fill color
- AC1015 and AC1018 DXF versions
- print PNG color verification
- degenerate entity filtering

## Files
- `/tmp/dxf-colorize-test/asym_test.dxf`
- `/tmp/dxf-colorize-test/sym_test.dxf`
- `/Users/davec/Desktop/DXF/Document.dxf`
- `/Volumes/davec/3cl/design/monsterypodkladki.dxf`

_Importance: 4 · Confidence: 1_
