---
type: FileRead
title: Read TaggingScreen class in tui.py
description: Lines 224-303 of /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py
resource: agentmemory://observation/obs_muptjirr_cf8fbebe7af9
tags: ["Textual TUI", "Screen class", "form validation", "argparse.Namespace", "headless tagging", "fileread"]
timestamp: 2026-10-01T17:39:14.234188+00:00
source: agentmemory
session_id: 20261001_123652_e706be
importance: 4
confidence: 1
---
# Summary

Read the TaggingScreen class definition from the project's TUI module. The screen builds a parameter form for image tagging, validates user input, and constructs an argparse.Namespace to delegate to a headless tagging run. This reveals how the interactive UI connects to the backend tagging logic.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py
- Class TaggingScreen extends textual Screen; collects tagging parameters and launches headless run
- Bindings: escape → back, ctrl+enter → submit
- Form fields: input-path, input-model (Select from AVAILABLE_MODELS), input-output-dir, opt-recursive (Switch, default True), opt-threshold (default 0.25), opt-max-tags (default 20), btn-run
- _run() gathers values, validates path, parses threshold/max_tags with fallback defaults, builds argparse.Namespace for headless execution
- Uses Textual widgets: Header, Footer, ScrollableContainer, Vertical, Horizontal, Label, Rule, Input, Select, Switch, Button

## Concepts
- Textual TUI
- Screen class
- form validation
- argparse.Namespace
- headless tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tui.py`

_Importance: 4 · Confidence: 1_
