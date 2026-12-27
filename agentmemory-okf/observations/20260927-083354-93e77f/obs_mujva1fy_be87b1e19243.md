---
type: Search
title: Filtered node classes in affinity-sdk nodes.js
description: Matched declarations for vector, curve, shape, image, pixel, and text node hierarchies
resource: agentmemory://observation/obs_mujva1fy_be87b1e19243
tags: ["Affinity SDK", "node class hierarchy", "nodes.js", "PhysicalNode", "VectorNode", "TextNode", "search"]
timestamp: 2026-09-27T13:41:14.060424+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 3
confidence: 1
---
# Summary

The grep inventoried 32 matching class declarations in /tmp/affinity-sdk/nodes.js, spanning text, vector, shape, curve, image, pixel, and measurement node hierarchies plus their definitions. This provides a quick map of relevant SDK node types and their inheritance relationships.

## Facts
- Line 2705: CurvesAdjustmentParameters extends HandleObject
- Line 2765: CurvesAdjustmentRasterNode extends AdjustmentRasterNode
- Line 2787: CurvesAdjustmentRasterNodeDefinition extends AdjustmentRasterNodeDefinition
- Line 6160: PixelateFilterParameters extends HandleObject
- Line 6195: PixelateFilterRasterNode extends FilterRasterNode
- Line 6214: PixelateFilterRasterNodeDefinition extends FilterRasterNodeDefinition
- Line 7693: TextNode extends PhysicalNode
- Line 7988: TextNodeDefinition extends PhysicalNodeDefinition
- Line 8003: ArtTextNode extends TextNode
- Line 8018: ArtTextNodeDefinition extends TextNodeDefinition
- Line 8037: FrameTextNode extends TextNode
- Line 8052: FrameTextNodeDefinition extends TextNodeDefinition
- Line 8071: CurvePathTextNode extends TextNode
- Line 8086: CurvePathTextNodeDefinition extends TextNodeDefinition
- Line 8105: PolyCurveTextNode extends TextNode
- Line 8120: PolyCurveTextNodeDefinition extends TextNodeDefinition
- Line 8139: ShapePathTextNode extends TextNode
- Line 8174: ShapePathTextNodeDefinition extends TextNodeDefinition
- Line 8193: TableTextNode extends TextNode
- Line 8208: TableTextNodeDefinition extends TextNodeDefinition
- Line 8227: ShapeTextNode extends TextNode
- Line 8262: ShapeTextNodeDefinition extends TextNodeDefinition
- Line 8281: VectorNode extends PhysicalNode
- Line 8512: VectorNodeDefinition extends PhysicalNodeDefinition
- Line 8629: MeasurementNode extends VectorNode
- Line 8682: MeasurementNodeDefinition extends VectorNodeDefinition
- Line 8804: ImageNode extends VectorNode
- Line 8915: ImageNodeDefinition extends VectorNodeDefinition
- Line 8947: PolyCurveNode extends VectorNode
- Line 9010: PolyCurveNodeDefinition extends VectorNodeDefinition
- Line 9046: ShapeNode extends VectorNode
- Line 9129: ShapeNodeDefinition extends VectorNodeDefinition
- No classes matching stroke or artboard appeared in the filtered output

## Concepts
- Affinity SDK
- node class hierarchy
- nodes.js
- PhysicalNode
- VectorNode
- TextNode

## Files
- `/tmp/affinity-sdk/nodes.js`

_Importance: 3 · Confidence: 1_
