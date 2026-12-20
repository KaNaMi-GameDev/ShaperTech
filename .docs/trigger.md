# STTrigger

[Documentation home](../README.md)

`STTrigger` extends `Polygon2D` and builds a 3D `Area3D` from the drawn
polygon. Its convex trigger volume spans from the reference plane to
`geometry_height`; it does not create a visible runtime mesh or use a Materials
resource.

## Geometry and placement

The polygon needs at least three usable points. Horizontal coordinates follow
the same scale, rotation, output-parent, and ancestor-container rules as other
polygon builders. Height and vertical placement use 3D units:

```text
area_y = geometry_distance + geometry_position_offset.y
         + sum(ancestor STContainer.height_offset)
```

`geometry_height` is measured upward from that reference plane. A positive
height is needed for a nonzero volume. `geometry_position_offset.x/z` shifts the
horizontal footprint before `geometry_scale` division; `geometry_scale` defaults
to `32.0`.

Collision is represented by one `ConvexPolygonShape3D`. Concave outlines are
converted to their convex hull for collision, so the active volume fills inward
notches even though the editor indicator follows the triangulated outline. Use
a convex polygon when the exact collision footprint matters.

`parent_custom_node`, `parent_sync_position`, `pivot_enabled`, and
`pivot_external` control output placement in the same way as other builders.
An ancestor `STContainer.build()` also builds descendant triggers.

## Collision and editor indicator

`STTriggerData.collision_enabled` defaults to `true`, and
`collision_enabled_in_editor` defaults to `false`. When enabled, the generated
`Area3D` receives a `ConvexPolygonShape3D` formed from the polygon's bottom and
top points. Both `monitoring` and `monitorable` follow the enabled state. Layer
and mask come from the Data resource.

In the editor, a translucent indicator mesh shows the volume after `build()`.
It is a generated preview, not the runtime collision shape. `STTrigger` has no
Materials resource; its indicator color is fixed by the module.

## Callbacks

The node exposes four script-assigned Callables:

| Callable | Connected signal | Argument |
| --- | --- | --- |
| `callback_body_entered` | `Area3D.body_entered` | `Node3D` |
| `callback_body_exited` | `Area3D.body_exited` | `Node3D` |
| `callback_area_entered` | `Area3D.area_entered` | `Area3D` |
| `callback_area_exited` | `Area3D.area_exited` | `Area3D` |

Assign callbacks before `build()`. The build connects each valid Callable to
its corresponding generated-area signal. You can also call `get_area()` after
building and connect signals directly.

## Tools and methods

The inspector provides Build, Expand/Shrink, horizontal/vertical Flip, and
Circle/Rectangle/Torus/Blob preset tools. Shape-editing tools rebuild after
applying their changes. Like other builders, property edits outside these
buttons require another `build()` call.

| Method | Result |
| --- | --- |
| `build() -> void` | Recreates the area shape and editor indicator |
| `get_area() -> Area3D` | Generated trigger area, or `null` before building |
| `get_random_point() -> Vector2` | Random point inside the drawn polygon |
| `get_pivot() -> Node3D` | External or generated pivot, or `null` when pivoting is disabled |
| `static get_all_nodes() -> Array[STTrigger]` | Triggers currently in the scene tree |

`STTriggerData.get_top_position()` returns `geometry_distance +
geometry_height`; it excludes offsets and ancestor container height.
