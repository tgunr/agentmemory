---
type: CommandRun
title: Python introspection of ezdxf DXFEntity.true_color failed
description: Attempted to read getter/setter source of true_color property on DXFEntity
resource: agentmemory://observation/obs_mumm7vnf_9669fcb800ae
tags: ["ezdxf", "DXFEntity", "true_color", "Python property introspection", "commandrun"]
timestamp: 2026-09-29T11:50:55.224502+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 3
confidence: 1
---
# Summary

A Python introspection command was run to inspect the true_color property descriptor on ezdxf's DXFEntity class. It failed with AttributeError because true_color is not an attribute of DXFEntity itself, indicating the property lives elsewhere in the class hierarchy or module. This matters for understanding where color handling is implemented in the codebase.

## Facts
- Command: python3 heredoc importing inspect and ezdxf.entities.dxfentity to print DXFEntity.true_color.fget and .fset source
- Result: AttributeError: type object 'DXFEntity' has no attribute 'true_color'
- Exit code: 1; no output source printed for getter or setter
- Implies true_color property is not defined directly on DXFEntity class; may exist on a subclass or elsewhere in ezdxf

## Concepts
- ezdxf
- DXFEntity
- true_color
- Python property introspection

## Files
- `ezdxf/entities/dxfentity.py`

_Importance: 3 · Confidence: 1_
