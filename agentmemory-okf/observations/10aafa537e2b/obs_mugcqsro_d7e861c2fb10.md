---
type: file_write
title: Convert pipe union annotations to Union[...] in hermes_constants.py
description: Post-tool AST transformation on hermes constants file
resource: agentmemory://observation/obs_mugcqsro_d7e861c2fb10
tags: ["AST type annotation transformation", "PEP 604 union types", "typing.Union", "Python AST NodeTransformer", "file_write"]
timestamp: 2026-09-25T02:39:04.737311+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A Python script parsed hermes_constants.py with ast, used a NodeTransformer subclass to rewrite PEP 604 union syntax (X | Y) into typing.Union subscript form across function signatures and annotated assignments, then unparsed and wrote the modified source back to the same file.

## Facts
- Modified file: /Users/davec/.hermes/hermes-agent/hermes_constants.py
- Tool: execute_code (post_tool_call hook)
- Transformed X | Y type annotations into ast.Subscript with Union[...] tuple
- Transformer handled FunctionDef and AsyncFunctionDef for return and all argument annotations (args, vararg, kwarg, kwonlyargs, posonlyargs)
- Also visited AnnAssign nodes for annotated assignments
- String annotations containing | were noted but not parsed
- Execution duration: 129.49 seconds; output: "Done with updated transformer"

## Concepts
- AST type annotation transformation
- PEP 604 union types
- typing.Union
- Python AST NodeTransformer

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 5 · Confidence: 1_
