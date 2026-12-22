# Store

Saves values for the place or for a player's account, on the server.

## Place values

| Method | What it does |
| --- | --- |
| Get(key) | Returns the value saved under `key`, or `nil`. |
| Set(key, value) | Saves `value` under `key`. `nil` deletes the key. |
| Keys() | Returns every key, in alphabetical order. |

Without a Player, values are saved beside the place file, in `town.aestore` next to `town.aepl`. Copying the place with its sidecar copies its saved values.

A change is written about two seconds after the last Set and when the server shuts down. Continuous writes reach disk at least every ten seconds. Get sees a value as soon as Set returns. A crash can lose up to ten seconds of changes, but never leaves a half-written file.

## Player saves

Pass a Player with a verified Aero account to use that player's cloud save instead.

| Method | What it does |
| --- | --- |
| Get(player, key) | Returns that player's value under `key`, or `nil`. |
| Set(player, key, value) | Saves `value` for that player. `nil` deletes the key. |
| Keys(player) | Returns every key in that player's save, in alphabetical order. |

Player saves are stored in Aero Cloud for that account and this place. A player keeps their data when they leave and gets it back on any hosted server running the place. A save cannot be read from another place or by another player.

Set writes to Aero Cloud at once. A failed write raises an error and keeps the old value. Get(player, key) loads the save when the player joins.

Player saves need a hosted server. A local server, a Studio playtest, or a player without a verified account raises an error.

## Values

`key` is a string. `value` can be a boolean, number, string, Vector3, CFrame, Color3, or a table of those. Tables cannot contain Instances, and the call raises an error if one does.

Call these methods from a Script. A LocalScript raises an error instead, because a client cannot read or write the save.

## Limits

| Limit | Value |
| --- | --- |
| Key length | 256 bytes |
| Keys | 4096 per place, or per account per place |
| Size | 16 MiB per place, or per account per place |

## Example

```lua
local store = game:GetService("Store")

local wins = store:Get("wins") or 0
store:Set("wins", wins + 1)

store:Set("inventory", { "sword", "torch" })
print(store:Get("inventory")[1])

local function addWin(player)
    store:Set(player, "wins", (store:Get(player, "wins") or 0) + 1)
end
```

A playtest reads the place's saved values and writes to a temporary copy, so testing never changes the real save.

## See also

- [Saving data](../guides/saving-data.md) (loading on join and saving on change)
- [API Reference](../api/index.md)
