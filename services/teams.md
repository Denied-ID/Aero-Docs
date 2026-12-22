# Teams

The teams in a place.

Team instances parented here are available to scripts and to spawn selection. A [Player](player.md)'s Team is a Team from this service.

## Members

Teams adds no events or methods of its own. What it has comes from [Instance](../globals/instance.md).

## Example

```lua
local Teams = game:GetService("Teams")
local Players = game:GetService("Players")

local red = Instance.new("Team")
red.Name = "Red"
red.AutoAssign = true
red.Parent = Teams

Players.PlayerAdded:Connect(function (player)
    player.TeamChanged:Connect(function ()
        print(player.Name, player.Team and player.Team.Name or "none")
    end)
end)
```

## See also

- [Team](../classes/team.md) (one team)
- [Player](../classes/player.md) (Team and TeamChanged)
- [SpawnPoint](../classes/spawnpoint.md) (spawns per team)
- [API Reference](../api/index.md)
