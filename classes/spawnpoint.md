# SpawnPoint

A marker in Workspace that says where a character appears. It draws no geometry and never collides.

When a character spawns, the engine picks an enabled SpawnPoint from Workspace. Players assigned to a team use that team's spawns. Otherwise the player's SpawnGroup is used, then StarterPlayer.SpawnGroup. When a named group has no enabled spawns, neutral SpawnPoints (empty Group) are used. Within the chosen group, players rotate through the enabled spawns in order, so repeated spawns spread out.

With no matching SpawnPoint, the character appears at the default spot near the origin.

## Properties

| Property | Type | What it does |
| --- | --- | --- |
| Position | Vector3 | Where the character root appears, in studs. |
| Orientation | Vector3 | Facing angles in degrees. The character turns to match. |
| Group | string | Spawn group this marker serves. Empty serves everyone. Default empty. |
| Enabled | boolean | False skips this marker. Default true. |

## Example

```lua
local point = Instance.new("SpawnPoint")
point.Name = "BlueSpawn"
point.Position = Vector3.new(40, 4, 0)
point.Orientation = Vector3.new(0, 180, 0)
point.Group = "Blue"
point.Parent = workspace
```

## See also

- [Teams](../services/teams.md) (team spawns and auto-assignment)
- [Team](team.md) (a team's name and color)
- [Players](../services/players.md) (spawning players)
- [API Reference](../api/index.md)
