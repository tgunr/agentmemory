---
type: file_edit
title: Update CLI usage instructions in estimator.py
description: Expanding command line argument documentation
resource: agentmemory://observation/obs_mxnv8vro_47f432be2e26
tags: ["CLI arguments", "command line interface", "argparse usage", "file_edit"]
timestamp: 2026-12-14T22:50:31.764734+00:00
source: agentmemory
session_id: local-1f72ab3b1e4caac267c2daf901f547ff313b76580d5590707eefa90ddb5ed823
importance: 3
confidence: 0.9
---
# Summary

The CLI help message in estimator.py was updated to reflect new optional command-line arguments for finishing, colors, and inlay colors. This ensures users are aware of the expanded feature set when providing incorrect arguments.

## Facts
- Added optional arguments to the usage string: --finish (none|solid|multi), --colors (N), and --inlay-colors (Red,Gold,Blue)
- The script is located at /Users/davec/Desktop/DXF/cost/estimator.py

## Concepts
- CLI arguments
- command line interface
- argparse usage

## Files
- `/Users/davec/Desktop/DXF/cost/estimator.py`

_Importance: 3 · Confidence: 0.9_
