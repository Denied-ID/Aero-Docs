# Team

A team players can be assigned to.

Create a Team under the [Teams](../services/teams.md) service. Set a [Player](player.md)'s Team from a server script to place that player on it. Clients see the team color beside the player on the roster and over the character's head.

## Properties

| Property | Type | What it does |
| --- | --- | --- |
| Name | string | The team name. Used as the spawn group when Player.SpawnGroup is empty. |
| Color | Color3 | Tint shown on the roster and the overhead name tag. Default white. |
| Score | number | A number for scripts to keep team score in. Default 0. |
| AutoAssign | boolean | True places joining players without a team on this team, smallest team first. Default false. |

## Example

```lua
local Teams = game:GetService("Teams")

local red = Instance.new("Team")
red.Name = "Red"
red.Color = Color3.new(0.9, 0.2, 0.2)
red.AutoAssign = true
red.Parent = Teams
```

## See also

- [Teams](../services/teams.md) (the team list)
- [Player](player.md) (Team and TeamChanged)
- [SpawnPoint](spawnpoint.md) (spawns per team)
- [API Reference](../api/index.md)
