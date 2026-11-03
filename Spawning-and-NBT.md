# Spawning & NBT

Everything you can configure on a PlayerMob from commands, command blocks, or
datapacks — no Java required. The entity id is **`playermob:player_mob`**.

```mcfunction
# A fully-random PlayerMob
/summon playermob:player_mob ~ ~ ~

# A passive-to-players, shy-of-zombies mob wearing a fixed bundled skin
/summon playermob:player_mob ~ ~ ~ {PlayerPersonality:2, HostilePersonality:4, SkinIndex:3}
```

---

## NBT keys

All keys are written at the **top level** of the entity tag (alongside vanilla mob
NBT like `Health`, `HandItems`, etc.).

| Key | Type | Range / values | Meaning |
|---|---|---|---|
| `PlayerPersonality` | int | `0`–`4` | Disposition toward **players** (and other PlayerMobs). |
| `HostilePersonality` | int | `0`–`4` | Disposition toward **hostile mobs** (zombies, skeletons…). |
| `AnimalPersonality` | int | `0`–`4` | Disposition toward **passive animals**. |
| `VillagerPersonality` | int | `0`–`4` | Disposition toward **villagers & wandering traders**. |
| `SkinIndex` | int | `0`–`8` | Which of the 9 bundled vanilla skins to wear. Out-of-range → `0`. |
| `SkinTextureUrl` | string | Mojang texture URL | Pin a specific URL skin (overrides `SkinIndex` visually). |
| `SkinPlayerName` | string | player name or UUID | Wear that player's **real, current skin** — resolved off-thread (or a matching local-folder file, resolved instantly) once the mob is added to the world. Ignored if `SkinTextureUrl`/`SkinIndex` is also present (an explicit URL always wins). |
| `SkinSlim` | bool | `0` / `1` | Marks the URL skin as slim. *(Renders wide in v0.15.0 — see [[Custom Skins]].)* |
| `ClosesDoors` | bool | `0` / `1` | `1` = closes wooden doors behind itself; `0` = leaves them open. |

Standard vanilla mob NBT works too — `HandItems`, `ArmorItems`, `Health`,
`CustomName`, `NoAI`, and so on.

> ⚠️ **`attributes` is lowercase.** Vanilla's own attribute-list tag is `attributes` (not
> `Attributes`) on the versions this mod targets — e.g. `{attributes:[{id:"minecraft:generic.scale",base:2.0}]}`.
> `/summon` silently drops unrecognized top-level keys instead of erroring, so a capitalized
> `Attributes:[...]` looks like it worked but is quietly ignored — check with
> `/data get entity <mob> attributes` if a value you set isn't taking effect.

### Summon a mob wearing a named player's skin, with any other NBT

`SkinPlayerName` composes with everything else on this page — one command, any combination:

```mcfunction
/summon playermob:player_mob ~ ~1 ~ {SkinPlayerName:"Notch", CustomName:'"Notch"', Friendliness:10, attributes:[{id:"minecraft:generic.scale",base:2.0}]}
```

The mob appears immediately on a rolled fallback skin, then flips to Notch's real skin a moment
later once the async lookup resolves (or keeps the fallback if the name can't be resolved — same
behaviour as `/playermob summon`, see [[Custom Skins]]). Note that `SkinPlayerName` **doesn't set a
nameplate by itself** — add `CustomName` too if you want the mob targetable by name (e.g. via
`/playermob order`).

### Personality ordinals

The four personality keys take a `Personality` **ordinal**:

| Ordinal | Personality | Behaviour |
|:-:|---|---|
| `0` | `AGGRESSIVE` | Targets and attacks (weapon-aware). |
| `1` | `FRIENDLY` | Approaches, looks, crouch-greets, tosses gifts. |
| `2` | `PASSIVE` | Ignores. |
| `3` | `SKEPTICAL` | Stops and stares; readies a weapon/shield if approached. |
| `4` | `SHY` | Flees and hides near cover. |

> ⚠️ **These ordinals are a save contract.** They're referenced by NBT, spawn-egg
> `entity_data`, and saved worlds — the enum order is frozen
> (`AGGRESSIVE=0 … SHY=4`). Don't expect it to change; if you store them, store the
> number.

### The allow-matrix

Not every personality is valid for every category (you can't be "skeptical of a
cow"). A value outside a category's allowed set is **silently clamped to that
category's default** — so a bad combination degrades gracefully rather than
crashing.

| Category (key) | Allowed personalities | Default |
|---|---|---|
| Players (`PlayerPersonality`) | Aggressive, Friendly, Passive, Skeptical, Shy | **Passive** (`2`) |
| Hostile mobs (`HostilePersonality`) | Aggressive, Passive, Skeptical, Shy *(no Friendly)* | **Aggressive** (`0`) |
| Animals (`AnimalPersonality`) | Aggressive, Friendly, Passive *(no Skeptical/Shy)* | **Passive** (`2`) |
| Villagers (`VillagerPersonality`) | Aggressive, Friendly, Passive *(no Skeptical/Shy)* | **Passive** (`2`) |

Those defaults reproduce the original single-stance behaviour: **fights hostile
mobs, ignores everything else.**

---

## How spawn-time rolling works

Whether an unspecified field is *randomised* or *left at its default* depends on the
spawn path:

- **Bare `/summon playermob:player_mob`** (no NBT tag) → the mob **randomises
  everything**: a skin (~70 % bundled / ~30 % URL — see [[Custom Skins]]), every
  personality category (uniformly over its allowed set), and a 50/50
  door-closing habit.
- **`/summon … {…}` with an NBT tag** → only the keys you provide are applied.
  Anything you omit takes the **default** shown above (skin index `0`, no URL skin,
  doors left open) rather than a random roll.
- **Spawn eggs** → see below.

> **Want a fully deterministic mob?** Set all four personality keys (plus a skin and
> `ClosesDoors` if you care). Then the spawn path doesn't matter — there's nothing
> left to roll.

---

## Spawn eggs

Six spawn eggs are registered, all in the **Spawn Eggs** creative tab:

| Item id | Effect |
|---|---|
| `playermob:player_mob_spawn_egg` | Fully random (every category rolled). |
| `playermob:player_mob_aggressive_spawn_egg` | Pins **players → Aggressive**; rolls the rest. |
| `playermob:player_mob_friendly_spawn_egg` | Pins **players → Friendly**; rolls the rest. |
| `playermob:player_mob_passive_spawn_egg` | Pins **players → Passive**; rolls the rest. |
| `playermob:player_mob_skeptical_spawn_egg` | Pins **players → Skeptical**; rolls the rest. |
| `playermob:player_mob_shy_spawn_egg` | Pins **players → Shy**; rolls the rest. |

The archetype eggs work by stamping a `minecraft:entity_data` component containing
`{PlayerPersonality:N}` onto the spawned mob; the mob's spawn logic marks that
category as deliberately-set and **randomises only the other three**. So a Shy egg
gives you a mob that's shy of *you* but random toward zombies, animals, and
villagers.

You can build the same thing yourself by giving any player a spawn egg with an
`entity_data` component — e.g. a mob that's friendly to villagers:

```mcfunction
/give @s playermob:player_mob_spawn_egg[entity_data={id:"playermob:player_mob",VillagerPersonality:1}]
```

---

## Equipping weapons & armor

PlayerMob's combat is **weapon-aware**: hand it a crossbow or bow and it fires from
range; a sword/axe (or empty hands) and it closes in (see [[AI Goals]]). The
repo-documented way to equip an already-spawned mob is `/item replace`:

```mcfunction
/item replace entity @e[type=playermob:player_mob,limit=1] weapon.mainhand with minecraft:crossbow
/item replace entity @e[type=playermob:player_mob,limit=1] armor.chest    with minecraft:iron_chestplate
```

Or equip at summon time with vanilla `HandItems` / `ArmorItems`:

```mcfunction
/summon playermob:player_mob ~ ~ ~ {HandItems:[{id:"minecraft:bow",count:1},{}], HostilePersonality:0}
```

> PlayerMob spawns unarmoured by default and has 20 HP (lower than a Pillager's 24),
> so equipping armor noticeably changes its survivability. Full attribute defaults
> are in [[Entity API Reference]].

### Backpack gear shown on the body (0.118.0+)

A PlayerMob also has an 8-slot backpack (`Inventory` NBT). Gear in it is drawn on
the mob's body, so you can see what it carries:

| Backpack item | Where it shows |
|---|---|
| Swords, bows, crossbows, tridents, maces (spears on 26.x) | Crossed on the back, first two only |
| Shield | Flat on the back, over the weapons |
| Banner | Behind the head |
| Pickaxes, axes, shovels, hoes | At the thighs, first two only |
| Arrows (any) | Quiver at the shoulder; spectral arrows win |

```mcfunction
/summon playermob:player_mob ~ ~ ~ {Inventory:[{id:"minecraft:iron_sword",count:1},{id:"minecraft:shield",count:1},{id:"minecraft:iron_pickaxe",count:1},{id:"minecraft:arrow",count:16}]}
```

**Modded items** show too. On 1.20.1 / 1.21.1 an item qualifies when its class extends
the vanilla one (`SwordItem`, `DiggerItem`, `BowItem`, `CrossbowItem`, `TridentItem`,
`MaceItem`, `ShieldItem`, `BannerItem`, `ArrowItem`). On 26.x, where swords and tools
are data-driven, it qualifies when it is in the vanilla item tag (`#minecraft:swords`,
`#minecraft:pickaxes`, `#minecraft:axes`, `#minecraft:shovels`, `#minecraft:hoes`,
`#minecraft:spears`). The rest still go by class. Items in the hands are drawn by the
normal held-item layer, not this one.

Server owners can hide it with `carriedGear=false` in `config/playermob.properties`,
or for the session with `/playermob carriedgear off`.

**Per-mob limit (0.119.0+).** `CarriedGearLimit` caps how many of a mob's backpack gear
items show (each arrow stack counts as one; food, blocks and other items never count).
Leave it out to show everything; `0` hides all of it. Which items show is picked once
per mob, seeded by its UUID, so the same mob always wears the same ones. From Java:
`PlayerMobEntity#setCarriedGearLimit(int)` (`-1` = no limit).

```mcfunction
/summon playermob:player_mob ~ ~ ~ {CarriedGearLimit:2,Inventory:[{id:"minecraft:iron_sword",count:1},{id:"minecraft:shield",count:1},{id:"minecraft:iron_pickaxe",count:1},{id:"minecraft:arrow",count:16}]}
```

---

## Related

- Add the skins these mobs can roll → [[Custom Skins]]
- Read/set this state from Java → [[Personality System]] · [[Entity API Reference]]
