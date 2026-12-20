# ShaperTech

> **Important:** This documentation was created using AI. The module's code
> itself was not created by AI.

Draw polygons and lines in Godot's 2D workspace, then build them into 3D platforms,
floors, ramps, and walls. ShaperTech requires **Godot 4.8 or higher** and works in the editor
and at runtime.

![Four examples of 2D polygons and lines becoming 3D shapes](.docs/images/drawing-to-geometry.svg)

| Class | Draw | Build |
| --- | --- | --- |
| `STPolygon` | A closed polygon | An extrusion with top, bottom, and side faces |
| `STFloor` | A closed polygon | A flat surface with separate top and bottom faces |
| `STTrigger` | A closed polygon | A 3D `Area3D` trigger volume generated from the polygon |
| `STSlope` | Exactly two line points | A ramp with width, curves, and adjustable low corners |
| `STWall` | A line with two or more points | A zero-thickness wall with front and back faces |
| `STCable` | Exactly two line points | A sagging round tube between them, optionally swayed by wind |
| `STClutter` | A closed polygon | Randomly-scattered 3D node instances, optionally snapped to nearby surfaces |
| `STContainer` | A hierarchy of shapers | A recursively built group with additive height offsets |
| `STMarker` | A single point, with rotation and height | A live `Transform3D` for positioning a 3D node |
| `STAnchor3D` | A `Node3D` holding manually-placed 3D nodes | Repositions itself to match its 2D ancestry, so its children follow along |

## Start here

Copy this folder, including its resources and `.uid` files, to
`res://ShaperTech` in a Godot project. Let Godot import it, then create a shaper
node or attach its script to the matching `Polygon2D` or `Line2D`. Draw points,
configure **Data** and **Materials**, and press **Build**. Add a `Camera3D` and
lighting to view the result in 3D.

At the default scale, **32 drawing units equal 1 horizontal 3D unit**.
Set a positive height for extrusions: a new `STPolygonData` starts at height `0`.
Use an `STContainer` to build several shapers together.

## Guides

| Guide | Contents |
| --- | --- |
| [Getting started](.docs/getting-started.md) | Installation, scene setup, and your first platform |
| [Coordinates and building](.docs/coordinates-and-building.md) | Units, placement, build lifecycle, output nodes, and collision |
| [Polygon](.docs/polygon.md) | Extrusions, skew, presets, offset, and flip tools |
| [Floor](.docs/floor.md) | Flat surfaces and ceilings |
| [Trigger](.docs/trigger.md) | Polygon trigger volumes, callbacks, and editor indicators |
| [Slope](.docs/slope.md) | Ramp direction, curves, flipped geometry, and corner heights |
| [Wall](.docs/wall.md) | Polylines, two-sided surfaces, and skew |
| [Terrain](.docs/terrain.md) | Heightmap grids from a noise or image texture |
| [Cable](.docs/cable.md) | Sagging tube cross-sections, independent per-point heights, and wind sway |
| [Clutter](.docs/clutter.md) | Randomized 3D node scattering and raycast snapping |
| [Materials and UVs](.docs/materials-and-uvs.md) | Surface groups, overrides, tiling, direction, and winding |
| [Containers](.docs/containers.md) | Recursive builds, editor startup behavior, and height offsets |
| [Markers](.docs/markers.md) | Converting a 2D marker's position, rotation, and height into a 3D transform |
| [Anchors 3D](.docs/anchors-3d.md) | Keeping manually-placed 3D nodes in sync with a 2D container |
| [Scripting](.docs/scripting.md) | Runtime construction, resource sharing, and public methods |
| [Troubleshooting](.docs/troubleshooting.md) | Missing geometry, placement, textures, and performance |
| [Architecture](.docs/architecture.md) | Class responsibilities and the mesh-building pipeline |
| [Changelog](.docs/CHANGELOG.md) | Version history |

The illustrations are conceptual diagrams, not editor screenshots. ShaperTech
does not require an editor plugin, a project autoload, or third-party packages.
