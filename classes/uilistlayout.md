# UIListLayout

Stacks the children of the interface object it sits in along one axis.

Add a `UIListLayout` as a child of a [Frame](frame.md) or another interface object and its children stack top to bottom, or left to right. Each child keeps its own cross-axis [Position](frame.md) and [AnchorPoint](../globals/udim2.md), so a child centered on the cross axis stays centered. The layout never writes a child's `Position`: it hands out a slot on the fill axis instead, which is what makes a resize or a hidden child reshuffle without losing anyone's authored placement.

A child with `Visible` off occupies no slot, and the children with equal `LayoutOrder` keep the order they were added in.

## Properties

| Property | Type | What it does |
| --- | --- | --- |
| FillDirection | number | 0 stacks left to right, 1 stacks top to bottom. Anything else stacks top to bottom. |
| Padding | UDim | Space between adjacent children. The scale part is a fraction of the parent's size along the fill axis, and the offset part is pixels. Never added before the first or after the last child. |
| SortOrder | number | 1 sorts children by `Name`, 2 sorts by `LayoutOrder`. The default is 2. |

`AbsoluteContentSize` holds the measured extent of the laid-out children in pixels. It is written by the layout pass, so a frame that sizes itself to its content reads it after the frame has been presented once.

## Members

UIListLayout adds no members of its own. What it has comes from [Instance](../globals/instance.md).

## Example

```lua
local playerGui = game:GetService("Players").LocalPlayer.PlayerGui

local screen = Instance.new("ScreenGui")
screen.Parent = playerGui

local list = Instance.new("Frame", screen)
list.Size = UDim2.new(0, 220, 1, -72)

local layout = Instance.new("UIListLayout", list)
layout.FillDirection = 1
layout.Padding = UDim.new(0, 8)
layout.SortOrder = 2

for i = 1, 5 do
    local row = Instance.new("Frame", list)
    row.Size = UDim2.new(1, 0, 0, 32)
    row.LayoutOrder = i
end
```

## See also

- [UIPadding](uipadding.md) (insets the area the list stacks inside)
- [UICorner](uicorner.md) (rounds the corners of the same object)
- [Frame](frame.md) (the usual parent)
- [API Reference](../api/index.md)
