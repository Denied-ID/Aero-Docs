# AudioBus

A mixing node for sounds. It sets Volume, Pitch, and Reverb for every Sound it contains.

Parent an AudioBus to Audio, to Workspace, or to another AudioBus. Every Sound and every nested AudioBus inside it shares its Volume and Pitch. Reverb comes from the nearest AudioBus above the Sound. Audio.MasterVolume is the master gain above all of them.

## Properties

| Property | Type | What it does |
| --- | --- | --- |
| Volume | number | 0 to 1, clamped. Default 1. Multiplies every sound under the bus. |
| Pitch | number | 0.25 to 4, clamped. Default 1. Multiplies the PlaybackSpeed of every sound under the bus. |
| Reverb | string | Preset for sounds whose nearest AudioBus is this one. Default `NoReverb`. |

`Reverb` takes `NoReverb`, `Room`, `Hall`, `Cave`, or `Outdoor`. Any other value is rejected and leaves the current preset alone.

## Example

```lua
local Audio = game:GetService("Audio")

local music = Instance.new("AudioBus")
music.Name = "Music"
music.Volume = 0.6
music.Reverb = "Hall"
music.Parent = Audio

local effect = Instance.new("AudioBus")
effect.Name = "MusicEffect"
effect.Pitch = 0.9
effect.Parent = music

local track = Instance.new("Sound")
track.SoundId = "aeroasset:42"
track.Looped = true
track.Parent = effect
track:Play()
```

## Members

AudioBus adds nothing beyond the properties above. What it has comes from [Instance](../globals/instance.md).

## See also

- [Sound](sound.md) (the clip player that routes through a bus)
- [Audio](../services/audio.md) (the master gain)
- [API Reference](../api/index.md)
