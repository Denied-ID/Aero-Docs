# Saving data

Values that outlast the session, either beside the place or with a player's Aero account.

The [Store](../services/store.md) service runs on the server. A LocalScript that calls it raises an error.

## Place values

Get returns nil for a key that has no value yet.

```lua
local store = game:GetService("Store")

local wins = store:Get("wins") or 0
```

Set saves right away and the store handles the disk. It writes about two seconds after the last Set, at least every ten seconds while a script keeps setting, and flushes pending changes at shutdown. A crash can lose up to ten seconds of changes, never a half-written file.

```lua
store:Set("wins", wins + 1)
```

## Player saves

On a hosted server, pass the Player to save with the player's Aero account. Aero Cloud keeps the save for that account and place, so the player gets it back on any hosted server running the place.

```lua
local function saveWin(player)
    local wins = store:Get(player, "wins") or 0
    store:Set(player, "wins", wins + 1)
end
```

Set writes to Aero Cloud at once. Get(player, key) loads the save when the player joins. A failed write raises an error and keeps the old value. A local server or a playtest has no Aero Cloud account save, so those calls raise an error there.

## Other players on a local server

On a local server, keys are flat for the whole place. Put the UserId in the key when a value belongs to one player.

```lua
local key = player.UserId .. ":wins"
```

Connect to `PlayerAdded` first, then walk the players already present, or a script can miss an early join.

```lua
local Players = game:GetService("Players")
local store = game:GetService("Store")

local function load(player)
    local wins = store:Get(player.UserId .. ":wins") or 0
    print(player.Name, "has", wins, "wins")
end

Players.PlayerAdded:Connect(load)

for _, player in ipairs(Players:GetPlayers()) do
    load(player)
end
```

On a hosted server, pass the Player instead. The save loads on join and needs no UserId prefix.

```lua
local function load(player)
    local wins = store:Get(player, "wins") or 0
    print(player.Name, "has", wins, "wins")
end
```

## What a value can be

A boolean, a number, a string, a Vector3, a CFrame, a Color3, or a table of those. Instances cannot be saved, and a table holding one raises an error. Keys are limited to 256 bytes, 4096 keys and 16 MiB, per place or per account per place.

## Show it to the player

Clients cannot read the store, so send them a copy when a value changes.

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local winsChanged = ReplicatedStorage:WaitForChild("WinsChanged")

winsChanged:FireClient(player, wins)
```

The client listens with `OnClientEvent` and draws what arrives.

A playtest reads the place's saved values and writes to a temporary copy, so testing never changes the real save. Account saves are not available in a playtest. [Testing your place](../tutorials/testing-your-place.md) covers the rest of what a test run does.

## See also

- [Store](../services/store.md) (the calls and their write timing)
- [Players](../services/players.md) (joins, leaves, and the players already present)
- [RemoteEvent](../classes/remoteevent.md) (sending a saved value to a client)
- [Testing your place](../tutorials/testing-your-place.md) (the playtest copy of the save)
- [API Reference](../api/index.md)
