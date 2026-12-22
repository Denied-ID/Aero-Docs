# UIPadding

Insets the content area of the interface object it sits in.

Add a `UIPadding` as a child of a [Frame](frame.md) or another interface object and its children resolve their `Position` and `Size` against what is left after the insets. It works with or without a [UIListLayout](uilistlayout.md): a list stacks inside the inset area either way.

Each side is one UDim. A side never goes below zero or past half the parent's extent on that axis, so two sides can never push the content area inside out.

## Properties

| Property | Type | What it does |
| --- | --- | --- |
| PaddingLeft | UDim | Inset on the left. The scale part is a fraction of the parent's width, the offset part is pixels. |
| PaddingRight | UDim | Inset on the right, resolved the same way. |
| PaddingTop | UDim | Inset on the top, a fraction of the parent's height. |
| PaddingBottom | UDim | Inset on the bottom, resolved the same way. |

## Members

UIPadding adds no members of its own. What it has comes from [Instance](../globals/instance.md).

## Example

```lua
local playerGui = game:GetService("Players").LocalPlayer.PlayerGui

local screen = Instance.new("ScreenGui")
screen.Parent = playerGui

local panel = Instance.new("Frame", screen)
panel.Size = UDim2.new(0, 240, 0, 160)

local inset = Instance.new("UIPadding", panel)
inset.PaddingLeft = UDim.new(0, 12)
inset.PaddingRight = UDim.new(0, 12)
inset.PaddingTop = UDim.new(0, 8)
inset.PaddingBottom = UDim.new(0, 8)

local label = Instance.new("TextLabel", panel)
label.Size = UDim2.new(1, 0, 1, 0)
label.Text = "Inside the inset"
```

## See also

- [UIListLayout](uilistlayout.md) (stacks children inside the inset area)
- [UICorner](uicorner.md) (rounds the corners of the same object)
- [Frame](frame.md) (the usual parent)
- [API Reference](../api/index.md)
