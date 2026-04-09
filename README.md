# BB Pets - Universal Pet System

`BB Pets` is a persistent pet framework for Garry's Mod that adds player-owned companions with AI behavior, progression, customization, combat equipment, admin-created pet types, and database-backed persistence.

It is designed to work both as a gameplay addon and as a content framework. Players can own multiple pets, spawn them from inventory, level them up, unlock parts through skill trees, and interact with them through a dedicated menu. Server staff can also create custom pet types in-game without hardcoding every new pet in Lua.

## Features

- Persistent player-owned pets
- Spawn and despawn pets from inventory or commands
- Follow, idle, attack, move-to-point, and forced-target behaviors
- Leveling, XP gain, skill points, and progression
- Multiple skill tree archetypes
- Unlockable pet parts tied to progression
- Cosmetic and functional attachments
- Ranged, melee, and support equipment
- Custom tracer and combat effect support
- Pet interaction UI with attention lines and heart effects
- Skin switching
- Admin panel for custom pet type creation and management
- SQLite support out of the box
- MySQL support through `mysqloo`
- Runtime syncing of custom pet definitions to clients

## Core Gameplay

Each player can own one or more pets. Owned pets are stored in the database and can be spawned on demand.

Once spawned, a pet can:

- follow its owner
- idle near its owner
- attack valid targets
- move to a world position on command
- focus a forced player target on command
- equip unlocked parts
- gain XP and level up
- unlock skills and receive stat buffs

The system supports persistent pet instances, which means pet level, XP, skin, skills, and equipped parts are saved and restored.

## Pet Systems

### 1. Progression

Pets gain XP from multiple sources:

- feeding
- passive XP over time
- NPC kills

When a pet levels up, it gains skill points that can be spent in its skill tree.

### 2. Skill Trees

Skill trees are defined in `lua/bb_pets/sh_pets_data.lua`.

The addon currently supports trees such as:

- `astromech`
- `combat`
- `combat_scifi_ranged_sw`
- `combat_ranged`
- `combat_melee`

Skills can:

- increase speed
- increase max health
- increase damage
- increase XP gain
- increase ranged accuracy
- unlock parts

### 3. Parts and Equipment

Parts are defined globally and can be unlocked through progression. A pet does not need a manually assigned "available parts" list to use modern progression-based parts; unlocked parts are derived from the skill tree.

Part categories include:

- ranged weapons
- melee weapons
- utility tools
- shields
- heal/support modules
- movement boosters

Equipped parts can apply continuous effects, timed effects, combat logic, or behavior changes.

### 4. Combat

The combat system supports different archetypes:

- sci-fi ranged
- standard ranged
- melee
- support/utility

Ranged pets support:

- accuracy modifiers
- random shot deviation
- tracer effects
- custom firing sounds
- target range logic

Melee and support pets support:

- close-range combat
- periodic aura effects
- shielding
- utility functions

## Direct Pet Commands

The addon includes a direct command state system.

Default controls:

- `I`: open pet inventory
- `V`: issue world command to active pet

Using `V`:

- aim at the world and press `V` to send the pet to that location
- aim at a player and press `V` to force the pet to attack that player
- press `V` again on the same target to cancel the forced attack

This gives the player more control than simple follow AI.

## Interaction Features

Pets support interaction features beyond combat:

- feeding
- give attention
- heart effects
- random attention dialogue
- rename
- skin changes

Attention lines are only triggered through the `Give Attention` interaction and are selected randomly from either pet-specific lines or the global fallback pool.

## Admin Features

Admins can manage the system in-game through the admin panel.

Current admin functionality includes:

- create custom pet types
- edit custom pet types
- browse registered pet types
- inspect player inventories by SteamID64
- delete custom pet types

### Custom Pet Type Creation

The admin creation view supports:

- pet key
- display name
- description
- model path
- pet type/category
- price
- model type (`npc` or `player`)
- available skins
- interact sound
- walk sound
- run sound
- attack sound
- walk animation
- run animation
- attack animation/sequence
- idle animation
- skill tree assignment

Custom pet definitions are persisted and reloaded from the configured database backend.

## Inventory and Store

The addon includes an inventory UI and a terminal/store UI.

Players can:

- view owned pets
- spawn owned pets by instance
- view owned parts
- browse the shop
- buy supported items

Inventory access is bound to `I` by default.

## Built-In Commands

### Player Commands

- `bb_spawnpet <type>`: spawn an owned pet by pet type
- `bb_despawnpet`: despawn the active pet
- `bb_listpets`: print available registered pet types
- `bb_mypets`: print owned pet instances

### Chat Commands

These use `BB_Pets.Config.CommandPrefix`, which defaults to `!`.

- `!pet <type>`
- `!despawnpet`
- `!listpets`
- `!mypets`
- `!feedpet`

### Admin Commands

- `bb_adminpanel`: open the admin panel
- `bb_givepet <player> <type>`: give a pet instance to a player
- `bb_givexp <amount>`: give XP to your active pet
- `bb_spawnterminal`: spawn the pet store terminal
- `bb_spawnbot`: request a test bot spawn
- `bb_debugdb`: inspect custom type table data

### Stress and Debug Commands

- `bb_stress_pets <count>`
- `bb_stress_pets_clear`
- `bb_stress_db`
- `bb_perf_log`

### Migration Command

- `bb_migrate_to_mysql`

## Installation

### Basic Installation

1. Place the addon folder inside `garrysmod/addons/`.
2. Make sure the folder name remains `bb_pets` if you rely on the current relative include paths.
3. Start the server once to allow the addon to initialize its data layer.

### SQLite Setup

SQLite works out of the box with no external dependency.

In `lua/bb_pets/sh_config.lua`:

```lua
Database = {
    driver = "sqlite",
}
```

### MySQL Setup

MySQL requires `mysqloo`.

In `lua/bb_pets/sh_config.lua`:

```lua
Database = {
    driver = "mysql",
    host   = "127.0.0.1",
    port   = 3306,
    user   = "gmod_user",
    pass   = "password",
    name   = "gmod_bb_pets",
}
```

If `mysqloo` fails to load, the addon automatically falls back to SQLite.

## Configuration

Main config file:

- `lua/bb_pets/sh_config.lua`

Current exposed options include:

- `FollowDistance`
- `TeleportDistance`
- `XPPerFeed`
- `FeedChance`
- `PassiveXPAmount`
- `PassiveXPInterval`
- `NPCKillXP`
- `XPPerLevel`
- `SaveInterval`
- `SandboxFree`
- `Database`
- `HUDDistance`
- `ThemeColor`
- `AccentColor`
- `CommandPrefix`

## File Overview

### Shared

- `lua/bb_pets/sh_config.lua`: addon configuration
- `lua/bb_pets/sh_core.lua`: shared helpers, pet registry, skill tree lookup, allowed-parts logic
- `lua/bb_pets/sh_pets_data.lua`: base pet definitions, parts, skill trees, attention lines

### Server

- `lua/bb_pets/server/sv_pets.lua`: spawn flow, inventory networking, command states, pet interaction, economy hooks
- `lua/bb_pets/server/sv_parts.lua`: part effects and combat logic
- `lua/bb_pets/server/sv_hooks.lua`: autosave and passive XP hooks
- `lua/bb_pets/server/sv_admin.lua`: admin networking and custom type management
- `lua/bb_pets/server/sv_commands.lua`: console and chat commands
- `lua/bb_pets/server/sv_database.lua`: SQLite backend
- `lua/bb_pets/server/sv_database_mysql.lua`: MySQL backend
- `lua/bb_pets/server/bb_pets_migrate.lua`: migration helpers

### Client

- `lua/bb_pets/client/cl_petmenu.lua`: main pet menu
- `lua/bb_pets/client/cl_inventory.lua`: inventory and shop UI
- `lua/bb_pets/client/cl_hud.lua`: floating HUD and heart effects
- `lua/bb_pets/client/cl_notify.lua`: notification HUD
- `lua/bb_pets/client/cl_parts.lua`: clientside part attachments
- `lua/bb_pets/client/views/`: pet/admin subviews

### Entities

- `lua/entities/bb_pet/`: pet entity logic
- `lua/entities/terminal/`: store terminal entity

### Effects

- `lua/effects/bb_pets_sw_blaster/`: custom sci-fi tracer effect

## Pet Entity Overview

The pet entity is responsible for:

- owner following
- pathing
- state changes
- XP and level handling
- applying buffs
- unlocking skills
- equipping parts
- handling interaction
- synchronization with persistent data

The current system extends the original simple state model with direct command states such as move-to-point and forced-target attack behaviors.

## Persistence

The addon persists:

- custom pet types
- owned pet instances
- pet XP
- pet level
- selected skin
- unlocked skills
- owned parts
- equipped parts
- assigned skill tree
- combat capability flags

Custom types are synchronized to clients after join so newly created admin pets are available in the UI without requiring static clientside definitions only.

## Dependencies

### Required

- Garry's Mod

### Optional

- `mysqloo` for MySQL support
- DarkRP money for balance display/charging
- PointShop 2 points for balance display when available

## Creating New Content

There are two main ways to extend the addon.

### 1. Define Pets in Lua

Register pets in `lua/bb_pets/sh_pets_data.lua` with:

- name
- description
- model
- type
- skins
- sounds
- animations
- skill tree
- stats and buffs

### 2. Create Pets Through the Admin Panel

Use `bb_adminpanel` and create a custom pet type in-game. This is useful for rapid iteration and roleplay servers that want live content editing.

### Adding New Parts

To add a new part, define it in `lua/bb_pets/sh_pets_data.lua` and implement its effect in `lua/bb_pets/server/sv_parts.lua` if it has gameplay behavior.

Recommended part definition fields include:

- `name`
- `description`
- `model`
- `bone`
- `offsetPos`
- `offsetAng`
- `effectKey` or matching logic path

### Adding New Skill Trees

Define the tree in `lua/bb_pets/sh_pets_data.lua`, then assign its key to the pet type.

Skill nodes can:

- require previous nodes
- connect visually to later nodes
- unlock parts
- run `onUnlock` logic

## Notes for Server Owners

- If you use MySQL, confirm `mysqloo` is installed correctly before switching the driver.
- If you run a roleplay server, review your money integration path in `sv_pets.lua`.
- The addon currently assumes one active pet per player at a time.
- Shop behavior can be expanded further if you want to sell more than the currently supported inventory items.
- Some presentation assets, sounds, or models may require your own content setup depending on how you expand the addon.

## Suggested Test Checklist

- spawn and despawn pets
- open inventory with `I`
- open admin panel
- create and edit a custom pet
- assign a skill tree
- unlock skills
- equip unlocked parts
- verify tracer, sound, and combat behavior
- verify attention lines only trigger through `Give Attention`
- verify command key `V` for move/attack/cancel
- verify persistence after reconnect or restart
- test both SQLite and MySQL if you support both

## Troubleshooting

### Pet does not spawn

Check:

- the player actually owns an instance of that pet type
- the pet type exists in the registry
- the model path is valid
- the database backend initialized correctly

### MySQL does not work

Check:

- `mysqloo` is installed
- the configured host, user, password, and database are correct
- the addon did not fall back to SQLite in server console

### Parts are not available

Check:

- the part is unlocked by the assigned skill tree
- the player owns the part
- the pet menu was refreshed after unlock

### Custom pet is not visible on clients

Check:

- the custom type was saved successfully
- the server synchronized custom types after join
- there are no Lua errors during client registration

## Version

Current version in the server bootstrap:

- `1.0.0`

## Dependencies

https://steamcommunity.com/sharedfiles/filedetails/?id=2281582165&searchtext=astromech

https://steamcommunity.com/sharedfiles/filedetails/?id=2229063290&searchtext=clone+wars+adventures
