# Audio

Global audio settings for the place. Sounds and AudioBus instances are usually parented here when they are 2D music or ambience. A Sound parented under a Part is 3D and uses the Part's position.

## Properties

| Property | Type | What it does |
| --- | --- | --- |
| MasterVolume | number | Gain multiplied into every sound in the place. Default 1. |

Reverb lives on [AudioBus](../classes/audiobus.md), so each bus picks its own preset.

## Members

Audio adds no events or methods of its own. What it has comes from [Instance](../globals/instance.md).

## Example

```lua
local Audio = game:GetService("Audio")

Audio.MasterVolume = 0.6
```

## See also

- [Sound](../classes/sound.md) (the clip player)
- [AudioBus](../classes/audiobus.md) (per-group volume, pitch, and reverb)
- [Instance](../globals/instance.md) (the shared members)
- [API Reference](../api/index.md)
