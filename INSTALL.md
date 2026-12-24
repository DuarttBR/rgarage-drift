# rgarage_drift — Installation

Drift scoring system. **No database** — state is kept on the vehicle entity
(StateBag), so there is no `.sql` to import.
Works on **vRP / vRPeX / Creative**, **ESX** and **QBCore**.

---

## 1. Dependencies

- `ox_lib`
- `oxmysql` (database mode)
- your framework (`vrp` / `es_extended` / `qb-core`)

Start them **before** `rgarage_drift` in `server.cfg`.

The server also needs **OneSync** enabled and **GTA game build 1604 or newer**:

```cfg
set sv_enforceGameBuild 1604
```

A newer build than this one is fine: keep yours.

## 2. Add to server.cfg

```cfg
ensure ox_lib
ensure rgarage_drift
```

## 3. Choose your framework — `shared/config.lua`

```lua
Config.Framework = "vrp"   -- "vrp" | "vrpex" | "esx" | "qb" | "standalone"
```

| Value | Use for |
|---|---|
| `"vrp"` | vRP clássico, Creative Network, Creative V5 |
| `"vrpex"` | VRPeX |
| `"esx"` | ESX / es_extended |
| `"qb"` | QBCore |
| `"standalone"` | no framework (no permission check) |

### vRP / vRPeX only — fxmanifest.lua

Keep this line **uncommented** in `shared_scripts` for `"vrp"`/`"vrpex"`:

```lua
shared_scripts {
    "@ox_lib/init.lua",
    "@vrp/lib/utils.lua",   -- required for vrp/vrpex
    "shared/config.lua",
    "shared/Locales.lua"
}
```

**For ESX / QB / standalone you MUST comment out / remove this line** — there
is no `vrp` resource on those servers, so the path is invalid and the resource
fails to start. The `vrp` entry in `dependencies` is already commented out.

## 4. Command — `shared/config.lua`

```lua
Config.EnableCommand = true
Config.Command       = "drift"   -- /drift installs drift on the car you drive, no item
Config.CommandGroups = { ["mechanic"] = true }   -- who may use it; server admins (ace "admin") always can. {} = anyone
Config.CommandGuided = true      -- true: pick the kit level, step out and do the guided install; false: installs on the spot
```

Removing it (`/undrift` or the ox_target option):

```lua
Config.Remove.groups    = {}     -- may remove it from ANY car (server admins always can)
Config.Remove.ownerOnly = false  -- anyone near the car (the drift belongs to the plate); true = only its owner
Config.OwnerCheck = { table = "garages_vehicles", userCol = "user_id", plateCol = "plate" }  -- vrp / vrpex
```

ESX checks `owned_vehicles.owner`, QBCore `player_vehicles.citizenid`; standalone has no owners.

## 5. Creating the item (step by step)

The item name is set in `shared/config.lua`:

```lua
Config.EnableItem = true
Config.ItemName   = "kitdrift"   -- name of the item in your inventory
```

This resource can **auto-register** the usable item, so in most cases you only
flip a switch. You never touch `client.lua` / `server.lua`.

### A) ox_inventory (works on QB and ESX)

1. In `shared/config.lua`:

```lua
Config.OxInventoryExport = true
```

2. Open `ox_inventory/data/items.lua` and paste:

```lua
['kitdrift'] = {
    label = 'Drift Kit',
    weight = 500,
    stack = true,
    close = true,
    description = 'Install drift mode on your vehicle',
    server = { export = 'rgarage_drift.useKitdriftItem' }
},
```

Done — using the item installs drift. **Nothing else to do.**

### B) QBCore (qb-inventory) / ESX / vRP — auto register

1. In `shared/config.lua`:

```lua
Config.RegisterUsableItem = true
```

2. Add the item to your inventory list:
   - **QBCore**: `qb-core/shared/items.lua`
     ```lua
     kitdrift = { name = 'kitdrift', label = 'Drift Kit', weight = 500, type = 'item', image = 'kitdrift.png', unique = false, useable = true, shouldClose = true, description = 'Drift installation kit' },
     ```
   - **ESX**: add `kitdrift` to your ESX items (DB `items` table).
   - **vRP / vRPeX**: add `kitdrift` to your itemlist.

The resource registers it as usable automatically
(`CreateUseableItem` on QB, `RegisterUsableItem` on ESX, vRP inventory def).
**No extra code needed.**

> Already register your items somewhere else? Set
> `Config.RegisterUsableItem = false` and just make your handler run the install
> for the player.

## 5b. Kit levels (one item each)

```lua
Config.DefaultKit = "pro"
Config.Kits = {
    street      = { item = "kitdrift_street", preset = { ... }, tune = { angle = {42, 55}, power = {-10, 5},  rearGrip = {-5, 10} },  handbrakeKick = false },
    pro         = { item = "kitdrift",        preset = {},      tune = { angle = {45, 62}, power = {-10, 10}, rearGrip = {-10, 10} }, handbrakeKick = true },
    competition = { item = "kitdrift_comp",   preset = { ... }, tune = { angle = {50, 70}, power = {-10, 15}, rearGrip = {-15, 10} }, handbrakeKick = true },
}
```

- Add **all three items** to your inventory (same way as `kitdrift` above). With
  `Config.RegisterUsableItem = true` every level's item is registered as usable.
- `preset` is written on top of `Config.DriftPreset`. Using another level on a car that already
  has drift swaps the kit (the original handling backup is kept).
- Cars installed before the levels existed are on `Config.DefaultKit`.
- `/drift` (staff, `Config.CommandGroups`) from the driver seat shows the kit levels; the player steps out and does the guided install without an item. `/drift <level>` skips the menu. `Config.CommandGuided = false` installs on the spot instead.

**Guided install** (`Config.Installation.mode = "guided"`, default): balloons over the car,
1. lock the differential (rear), 2. fit the angle kit (front wheel); swapping a level is one step.
`Config.Installation.steps` sets the time of each step; the server checks it and takes the item
at the end. F6 cancels, walking more than 10 m away cancels. `"classic"` = the old hood + countdown.

## 5c. Tune panel, handbrake kick and score

| Setting | What it does |
|---|---|
| `Config.Tune` | `/drifttune` at the wheel, stopped: steering angle, power and rear grip within the level's `tune` ranges. Saved on the car (by plate). Whoever drives it; `ownerOnly = true` limits it to the owner, `groups` and server admins |
| `Config.HandbrakeKick` | Levels with `handbrakeKick`: tapping SPACE on the throttle gives a short burst of power and lets the tyres go, so the car snaps into the slide |
| `Config.Score` | Drift score on screen: angle x speed, multiplier for holding the slide, banked when you straighten up, lost when you hit something. Best combo per car model kept on the player's PC |
| `Config.UITheme` | `"sport"` (panel, balloons and score). `Config.ThemeAccent.sport` sets the colour |

## 6. Notify / Progress — `shared/config.lua`

```lua
Config.Notify   = { enabled = true, type = "ox_lib" }
Config.Progress = { enabled = true, type = "event" }
```

---

## Quick start per framework

**vRP / Creative**: `Config.Framework = "vrp"`, keep `@vrp/lib/utils.lua`, add `kitdrift`, `ensure`.
**ESX**: `Config.Framework = "esx"`, comment out `@vrp/lib/utils.lua`, add `kitdrift` to ox_inventory, `ensure`.
**QBCore**: `Config.Framework = "qb"`, comment out `@vrp/lib/utils.lua`, add `kitdrift` to qb-core/ox_inventory, `ensure`.
