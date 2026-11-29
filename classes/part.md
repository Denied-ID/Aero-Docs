# Part

A solid object which is used as a basic building piece.

A `Part` is a physical object with a position, a size, a look, and a collision shape. Most of any place consists of parts that build the look and style of the game.

## Creating one

```lua
local part = Instance.new("Part")
part.Size = Vector3.new(4, 1, 2)
part.Position = Vector3.new(0, 5, 0)
part.Anchored = true
part.Parent = workspace
```

## Position and size

| Property | Type | What it does |
| --- | --- | --- |
| CFrame | CFrame | Position and rotation together. |
| Position | Vector3 | The center, in studs. |
| Orientation | Vector3 | Rotation in degrees. `Rotation` is an alias. |
| Size | Vector3 | Extents in studs. Each axis is clamped from 0.001 to 2048. |

Writing `CFrame` or `Position` on a part that belongs to a character moves the whole character so the limb lands there, not just the limb.

A Sphere uses its X value for all three axes. A Cylinder uses X for both X and Z and keeps Y, so setting `Size` to `(2, 5, 9)` on one reads back as `(2, 5, 2)`.

## Appearance

| Property | Type | What it does |
| --- | --- | --- |
| Color | Color3 | The surface color. |
| BrickColor | BrickColor | Reading returns the palette entry closest to `Color`. Writing also accepts a Color3. |
| Transparency | number | 0 is solid, 1 is invisible. Not clamped. |
| Reflectance | number | How mirror-like the surface is. Not clamped. |
| Metallic | number | Clamped from 0 to 1. |
| Roughness | number | Clamped from 0 to 1. |
| Material | Enum.Material | The surface material, by enum item, name, or number. `Enum.Material.Neon` (288) makes the part emissive; every other value renders the standard lit path. See Neon emission below. |
| Shape | Enum.PartType | The primitive shape. Also takes the strings `Block`, `Ball`, `Sphere`, `Cylinder`, `Wedge`, and `CornerWedge`. |

`BrickColor` is only a view of `Color`. The part stores channels, not a palette number, so two palette colors with the same channels are indistinguishable when read back.

`Shape` prefers the strings. The enum values for `Ball` and `Cylinder` are numbered differently from the stored shapes, so `Enum.PartType.Cylinder` gives you a sphere and `Enum.PartType.Ball` gives you a cylinder. [Enum](../globals/enum.md) holds the full list.

### Neon emission

Setting `Material` to `Enum.Material.Neon` (288) emits a fixed amount of light from the part's surface. The emission is a fixed multiple of the part's resolved color and surface tint, with no intensity property, and it is independent of the sun, ambient light, `CastShadow`, and any `PointLight`, `SpotLight`, or `SurfaceLight`. A Neon part stays visible in full darkness and uses none of the 16 dynamic light slots. Emission is proportional to opacity, so transparency still applies, and it honors face textures. With the `Dynamic` lighting technology, emission feeds the bloom post-processing for a halo; with `Compatibility`, emission is shaded to match `Dynamic` as closely as its no-post-processing pipeline allows and produces no halo. Materials other than Neon, and any unrecognized material number, render the standard lit path and emit nothing.

## Physics

| Property | Type | What it does |
| --- | --- | --- |
| Anchored | boolean | A part that does not fall or move on its own. |
| CanCollide | boolean | Whether other parts collide with it. |
| CanRender | boolean | Turn this off to hide the part and its shadow. Collision and transparency stay as you set them. Defaults to true. |
| CastShadow | boolean | Whether it casts a shadow. |
| Mass | number | Read-only. The size cubed times the density, or 0 when `Massless`. |
| Massless | boolean | Excludes the part from the assembly's mass. |
| Velocity | Vector3 | World velocity in studs per second. |
| AssemblyLinearVelocity | Vector3 | The part's own linear velocity. It reads and writes the same value as `Velocity`. |
| AssemblyAngularVelocity | Vector3 | The part's own angular velocity, in the solver's units. Nothing propagates it to other parts. |
| CustomPhysicalProperties | table or nil | Density, Friction, Elasticity, FrictionWeight, and ElasticityWeight, as a table. `nil` clears it. |

Writing a velocity value wakes a sleeping part, but only when the value actually changes.

## Events

| Event | Callback arguments | When it fires |
| --- | --- | --- |
| Touched | part | Fires when contact with another part began. |

It does not fire again while the two parts stay in contact, only after they separate and touch again. Handlers run in Scripts and LocalScripts.

## Surfaces

A part draws six faces, and each face has its own property. All six take an `Enum.SurfaceType`, a name, or a number.

| Property | Face |
| --- | --- |
| TopSurface | Top |
| BottomSurface | Bottom |
| FrontSurface | Front |
| BackSurface | Back |
| RightSurface | Right |
| LeftSurface | Left |

The faces are the same ones `Enum.NormalId` lists. Only `Studs` and `Inlet` survive a write. Every other value keeps its number but renders and reads back as `Smooth`. [Enum](../globals/enum.md) lists every item of both lists.

A face set to `Studs` or `Inlet` draws that pattern on the part's real surface. It is flat on a Block, follows the incline of a Wedge or CornerWedge, and wraps around a Cylinder or Sphere.

On a Sphere each surface slot owns the region facing it, so `TopSurface` covers the top cap and the six slots together cover the whole ball. Switching Shape keeps a face's setting, so studs configured on a block are still there after a round trip through another shape.

## Members

Part adds no members of its own beyond the properties above. What it has comes from [Instance](../globals/instance.md).

## Example

```lua
local platform = Instance.new("Part")
platform.Name = "Platform"
platform.Size = Vector3.new(20, 1, 20)
platform.Position = Vector3.new(0, 0, 0)
platform.Anchored = true
platform.Color = Color3.fromRGB(90, 140, 200)
platform.Parent = workspace
```

Any unanchored part starts falling as soon as it is parented into Workspace.

## See also

- [MeshPart](meshpart.md) (a part with a mesh shape)
- [CFrame](../globals/cframe.md) (positions and rotations)
- [Enum](../globals/enum.md) (materials, shapes, and surface types)
- [Instance](../globals/instance.md) (the shared members)
- [API Reference](../api/index.md)
