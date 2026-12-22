# ImageLabel

A picture on the screen.

An `ImageLabel` draws an image inside the bounds of a [Frame](frame.md). It has every Frame member and four settings of its own.

## Properties

| Property | Type | What it does |
| --- | --- | --- |
| Image | string | Path to the image, such as `Assets/Icon_Chat.png`, or `lucide:` plus an icon name, such as `lucide:settings`. Paths resolve from the folder the game runs in, and a missing file draws nothing. |
| ImageColor3 | Color3 | Tints the image. White leaves it unchanged. |
| ImageTransparency | number | 0 is solid, 1 is invisible. |
| ScaleType | number | 0 stretches the image to the frame, 1 fits it inside. Stored, but the image is drawn stretched either way. |

Images are file paths or `lucide:` names, not asset ids. A `lucide:` name draws one of the interface icons the engine ships, rasterised at the label's smaller side, so a non-square label centers a square icon instead of stretching it. A name the engine does not know draws nothing.

## Members

ImageLabel has every [Frame](frame.md) member, plus the shared [Instance](../globals/instance.md) members. It adds no methods of its own.

## Example

```lua
local playerGui = game:GetService("Players").LocalPlayer.PlayerGui

local screen = Instance.new("ScreenGui")
screen.Name = "Hud"
screen.Parent = playerGui

local icon = Instance.new("ImageLabel", screen)
icon.Size = UDim2.new(0, 64, 0, 64)
icon.Position = UDim2.new(0, 16, 0, 16)
icon.BackgroundTransparency = 1
icon.Image = "Assets/Icon_Chat.png"
icon.ScaleType = 1
icon.ImageColor3 = Color3.fromRGB(255, 220, 90)
```

A lucide name tints the same way and needs no file:

```lua
local gear = Instance.new("ImageLabel", screen)
gear.Size = UDim2.new(0, 24, 0, 24)
gear.BackgroundTransparency = 1
gear.Image = "lucide:settings"
gear.ImageColor3 = Color3.fromRGB(235, 235, 245)
```

## See also

- [Frame](frame.md) (the members this class starts from)
- [TextLabel](textlabel.md) (text instead of a picture)
- [Instance](../globals/instance.md) (the shared members)
- [API Reference](../api/index.md)
