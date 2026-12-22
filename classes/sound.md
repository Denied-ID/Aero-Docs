# Sound

Plays an audio clip. Put one under a Part for a 3D speaker, or anywhere else for a flat 2D sound.

`SoundId` points at an audio asset on Aero, written as an immutable content ID such as `aeroasset:42`. The engine decodes WAV and OGG Vorbis. The client downloads the asset through its content cache, so a sound starts as soon as the bytes arrive.

Playback runs on the client, never on the server. A server script that sets `Playing` or calls `Play` makes every client play. A client script plays only on that client.

## Where a sound sits

| Parent | Playback |
| --- | --- |
| Under a Part, at any depth | 3D. Position follows the Part, volume falls off with distance from the camera listener. |
| Anywhere else, such as Audio or Workspace | 2D. Full volume, centred stereo. |

For 3D sounds the listener sits at the camera, facing where the camera looks. Distance is measured from the brick to the camera in world units, and MinDistance and MaxDistance are given in studs.

## Properties

| Property | Type | What it does |
| --- | --- | --- |
| SoundId | string | The clip, as an `aeroasset:ID`. Empty or invalid clears it and stops playback. Clips longer than 10 minutes are refused. |
| Volume | number | 0 to 1, clamped. Default 1. Multiplied by its buses and `Audio.MasterVolume`. |
| Looped | boolean | Default false. Restart at the end instead of stopping. |
| Playing | boolean | Replicated play request. Setting true starts every client, false stops them and rewinds. A client write stays local. |
| PlaybackSpeed | number | 0.25 to 4, clamped. Default 1. 2 plays twice as fast and an octave up. |
| TimePosition | number | Seconds into the clip, 0 to 3600. Local to this client. Writes seek the playing voice, preview included. |
| MinDistance | number | Studs. Default 9. Full volume inside this distance. |
| MaxDistance | number | Studs. Default 500. Silent past this distance. |
| RollOff | string | `Inverse` (default), `Linear`, or `Exponential`. |
| IsPlaying | boolean | Read-only. True while this client is playing the sound. |
| IsPaused | boolean | Read-only. True while this client has it paused. |
| IsPreviewing | boolean | Read-only. True while a local preview voice plays. |

## Methods

| Method | What it does |
| --- | --- |
| Play() | Sets Playing to true and resumes a paused voice. |
| Pause() | Pauses playback on this client only. |
| Resume() | Resumes a paused voice on this client only. |
| Stop() | Stops normal and preview playback on this client and sets Playing to false. |
| Preview() | Plays the clip in 2D on this client without touching Playing. |
| StopPreview() | Stops a preview voice. |

Server scripts control playback through `Playing`, `Play`, and `Stop`, which replicate to every client. `Pause` and `Resume` act only on the machine that calls them. In Studio edit mode, `Preview` plays the clip through the Studio mixer, and the Properties panel has a Preview row that toggles the same thing.

## Events

| Event | When it fires |
| --- | --- |
| Ended | A non-looped clip played by this client reaches its end, or a preview finishes. |

Ended fires on each client separately, once that client's voice finishes.

## Rolling off with distance

With RollOff set to Inverse, gain at distance d is MinDistance / d until MaxDistance, and silent beyond it. Linear falls evenly between MinDistance and MaxDistance. Exponential falls as `(d / MinDistance) ^ -1`.

## Examples

A looping speaker on a brick:

```lua
local speaker = Instance.new("Part")
speaker.Anchored = true
speaker.Position = Vector3.new(10, 3, 0)
speaker.Parent = workspace

local hum = Instance.new("Sound")
hum.SoundId = "aeroasset:42"
hum.Looped = true
hum.MaxDistance = 250
hum.Parent = speaker
hum:Play()
```

Background music routed through a bus:

```lua
local Audio = game:GetService("Audio")

local music = Instance.new("AudioBus")
music.Name = "Music"
music.Volume = 0.5
music.Parent = Audio

local track = Instance.new("Sound")
track.SoundId = "aeroasset:7"
track.Looped = true
track.Parent = music
track:Play()
```

## See also

- [AudioBus](audiobus.md) (groups sounds under one Volume and Pitch)
- [Audio](../services/audio.md) (master volume)
- [Part](part.md) (a parent gives a sound a 3D position)
- [API Reference](../api/index.md)
