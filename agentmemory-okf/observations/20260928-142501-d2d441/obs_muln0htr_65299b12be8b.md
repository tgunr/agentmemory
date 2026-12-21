---
type: Error
title: DXF batch classification run failed: batch_classify.py ImportError (ezdxf)
description: All 115 batches failed; 0 previews generated for 2297 DXF files
resource: agentmemory://observation/obs_muln0htr_65299b12be8b
tags: ["DXF batch processing", "Python subprocess batching", "ImportError / missing dependency", "ezdxf library", "CAD pattern classification", "error"]
timestamp: 2026-09-28T19:25:24.157039+00:00
source: agentmemory
session_id: 20260928_142501_d2d441
importance: 5
confidence: 1
---
# Summary

The orchestration loop ran correctly but every invocation of the CAD pattern classifier died immediately at import time, with the traceback pointing to `import ezdxf` on line 20 of batch_classify.py. Because the script printed per-batch stderr and skipped, no JSON was collected and the final summary misleadingly showed 0/0 files instead of 2297 failures. The fix is to install the ezdxf dependency (or verify the interpreter/environment used by subprocess python3) before re-running, and to surface per-batch failures in the summary count.

## Facts
- Source files: /Users/davec/Desktop/DXF/Samples/DXF/*.dxf, sorted and split into 115 batches of 20 (last batch 17) = 2297 files
- Output directory: /Users/davec/Desktop/DXF/dxf-out
- Classifier script: /Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py
- Invocation: python3 script --outdir dxf-out --preview <file...> via subprocess.run with captured stdout/stderr
- Every batch returned non-zero exit; traceback originates at line 20 of batch_classify.py: `import ezdxf`
- Summary line reported "0 previews generated, 0 failures out of 0 files" because no batch produced parseable JSON
- Errors were not fatal to the loop: each failing batch printed stderr and was skipped via continue, so all 115 batches were attempted

## Concepts
- DXF batch processing
- Python subprocess batching
- ImportError / missing dependency
- ezdxf library
- CAD pattern classification

## Files
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`
- `/Users/davec/Desktop/DXF/Samples/DXF`
- `/Users/davec/Desktop/DXF/dxf-out`

_Importance: 5 · Confidence: 1_
