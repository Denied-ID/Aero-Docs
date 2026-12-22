# SurfaceGui

A layer of interface painted on one face of a part.

A `SurfaceGui` is the root of an interface tree that belongs to a part instead of the screen. Parent it to a part and choose a face, and its children lay out against that face. A child sized by scale fills the face. The canvas is the face size in studs at the surface density, capped at 4096 pixels on a side. A script can also leave the surface anywhere and point it at a part with `Adornee` instead of parenting it.

The surface itself saves, replicates, and runs through the same layout and draw path as a screen layer. Painting the laid out surface onto the 3D face is a separate renderer phase and has not landed yet, so a surface does not show on the part in the current build.

## Properties

| Property | Type | What it does |
| --- | --- | --- |
| Face | Face | Which face of the part carries the surface. Default Top. |
| Enabled | boolean | Whether the surface lays out and draws. |
| PixelsPerStud | number | Canvas pixels for each stud of face. Default 100. |
| Adornee | Part | The part the surface paints on. Empty means the parent part. |

## Members

SurfaceGui also has every interface member listed on [Frame](frame.md), including position, size, and the mouse events. Its own `Position` and `Size` are ignored by layout, because the canvas is always the face. The shared [Instance](../globals/instance.md) members come with it.

## Example

```lua
local part = workspace:WaitForChild("Sign")

local surface = Instance.new("SurfaceGui")
surface.Name = "FaceUi"
surface.Face = Enum.Face.Front
surface.Parent = part

local label = Instance.new("TextLabel", surface)
label.Size = UDim2.new(1, 0, 1, 0)
label.BackgroundTransparency = 1
label.Text = "Ready"
```

## See also

- [Frame](frame.md) (the container to put inside a surface)
- [ScreenGui](screengui.md) (the screen layer this mirrors)
- [Part](part.md) (the part a surface is parented to)
- [UDim2](../globals/udim2.md) (sizes and positions)
- [Instance](../globals/instance.md) (the shared members)
- [API Reference](../api/index.md)
