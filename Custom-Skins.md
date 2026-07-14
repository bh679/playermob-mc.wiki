# Custom Skins

> **New:** want to drop your own PNG skins in a folder instead of a datapack? See
> **[[Skin Sources]]** → *Local skin folder*. This page covers the **online / datapack** source, and
> [[Skin Sources]] is the overview of all three sources and how to toggle them.

PlayerMob loads its real-player skins from datapack JSON, using the same mechanism vanilla uses for
loot tables and recipes. **You can add skins with a datapack — no Java, no rebuild, no resource
pack.** There are three ways to grow the pool:

- **[Datapack — by texture URL](#option-a--by-texture-url)** (the original format).
- **[Datapack — by player name](#option-b--by-player-name-auto-resolve)** *(new)* — just name a player; PlayerMob
  resolves their skin for you.
- **[`/playermob summon`](#pinning-a-skin-in-game)** — spawn a single mob wearing a named player's skin.
- **`SkinPlayerName` NBT** *(new)* — the same name-resolve, but via raw `/summon ... {...}` so it
  composes with any other NBT in one command. See [[Spawning and NBT]].

Modders can also feed skins in programmatically — see [For mod developers](#for-mod-developers).

---

## Quick start

1. In a datapack, create a JSON file under:
   ```
   data/<your_namespace>/playermob_skins/<any_name>.json
   ```
2. Point it at a skin in **one** of two ways:
   ```json
   // by player name — PlayerMob resolves the skin (and arm model) automatically
   { "displayName": "Notch", "playerName": "Notch" }
   ```
   ```json
   // or by pre-resolved Mojang texture URL (the original format)
   {
     "displayName": "Steve The Builder",
     "textureUrl": "http://textures.minecraft.net/texture/fd82a31be355fae3842af8a66a208df602230a0fc748c7453e491e08377eb4c2",
     "model": "wide"
   }
   ```
3. Load the datapack and run `/reload`. New PlayerMobs can now roll your skin.

That's it. Each JSON file is one skin entry; drop in as many as you like. The file name only matters
for log lines — it's the JSON contents that count.

---

## Field reference

| Field | Required | Type | Notes |
|---|---|---|---|
| `displayName` | ✅ | non-blank string | Informational only — never rendered in-game. Documents which player/skin this is. |
| `textureUrl` | ⬥ one of | non-blank string | A Mojang texture URL, `http://textures.minecraft.net/texture/<hash>`. Used verbatim, no network. |
| `playerName` | ⬥ one of | non-blank string | A Minecraft username **or** UUID. Resolved to that player's current skin at load time. |
| `model` | ❌ | `"wide"` or `"slim"` | Arm variant. For a `textureUrl` entry it defaults to `"wide"`. For a `playerName` entry it is **auto-detected** from the resolved skin unless you set it explicitly. |

⬥ **An entry must have either `textureUrl` or `playerName`** (you may include both — the URL wins and
no resolution happens). An entry with neither, or a blank value, is **skipped with a `WARN` log line —
it does not break the reload**, so one bad file won't wipe out the rest of the pack.

---

## Option A — by texture URL

The `textureUrl` is the pre-resolved, content-hashed URL Mojang's CDN serves a skin PNG from — e.g.:

```
http://textures.minecraft.net/texture/fd82a31be355fae3842af8a66a208df602230a0fc748c7453e491e08377eb4c2
```

These URLs are **immutable** (the hash *is* the content), so a URL entry never touches the network at
runtime. Obtain one by:

- Decoding the base64 `textures` property from a profile
  (`https://sessionserver.mojang.com/session/minecraft/profile/<uuid>?unsigned=false`), or
- Using any "Minecraft skin URL" lookup tool/site, or
- Pointing it at any publicly-hosted 64×64 skin PNG that Mojang's texture server serves (custom skins
  work, not just real players').

---

## Option B — by player name (auto-resolve)

Don't want to hunt down a texture hash? Just give a **`playerName`**:

```json
{ "displayName": "The Notch", "playerName": "Notch" }
```

On load (and on every `/reload`), PlayerMob resolves the name to that player's current skin — the same
way vanilla bakes a skin into a `player_head`:

1. **name → UUID** via the server's name cache (this is what `usercache.json` persists), then
2. **UUID → skin URL + arm model** via the session service.

The resolved URL is then folded into the same pool as Option A. A UUID works in place of a username,
too. **The arm model (wide/slim) is detected for you** — omit `model` and you'll get the right arms; set
it only to force a variant.

Resolution is **asynchronous, off the server thread, and cached** for the session, so it never stalls a
reload or a spawn. Practical implications:

- **A name entry isn't in the pool until it resolves** (usually a fraction of a second). Early spawns
  just won't roll it yet.
- **Snapshot semantics.** Like a URL, a resolved skin is a snapshot taken when it resolved — it won't
  follow a later skin change until the next server start / `/reload`.
- **Online lookup required.** Resolving a name needs internet access from the server (it queries
  Mojang). If the name is unknown or the server is offline, the entry is simply dropped from the pool
  (logged), and nothing else is affected. URL entries (Option A) never need the network — prefer them
  for fully-offline packs.
- **Be reasonable with counts.** Mojang's name→UUID API is rate-limited. A few dozen names per pack is
  fine; thousands in one reload is not. The result is cached, so a name is only looked up once per
  session.

---

## How skin selection works

Every PlayerMob rolls its look once, at spawn. There are **three** skin sources (see [[Skin Sources]]
for the full picture and the on/off toggles):

1. **Bundled** skins — the built-in defaults. Every mob always rolls one as its base (and as a safe
   fallback for old clients).
2. **Online** skins — the datapack / resolved / mod entries described on this page, pooled in
   `PlayerMobSkinRegistry`.
3. **Local** skins — PNGs you drop in `config/playermob/skins` (see [[Skin Sources]]).

With the **custom-skin chance** (`customSkinChance`, default **0.4** ≈ 40 %) a freshly-spawned mob
*overrides* its bundled skin with a random entry from the combined **online + local** pool; the rest
keep a bundled default. So by default most mobs read as "a player" at a glance, with recognisable
custom skins as the occasional standout. You can tune that frequency (`0.0`–`1.0`) — see
**[[Skin Sources]] → Custom-skin chance**.

> If the registry is **empty**, the override roll is skipped entirely and every mob uses a bundled
> vanilla skin. Adding skins only ever *adds* to the override pool.

PlayerMob ships its own built-in pack (Mojang-staff, streamers, and notable-community skins in the
`playermob` namespace, under
[`data/playermob/playermob_skins/`](https://github.com/bh679/playermob-mc/tree/main/src/main/resources/data/playermob/playermob_skins)).
Your datapack entries are merged in alongside them; the combined pool is **de-duplicated by texture URL**,
so the same skin coming from two places only appears once.

---

## Wide vs slim arms

Both arm variants render correctly: the renderer bakes a wide and a slim player model and swaps per-mob.
A `"slim"` entry (or a `playerName` whose skin is slim) draws with Alex-style 3-pixel arms. For
`playerName` entries the variant is detected automatically, so you usually don't need the `model` field
at all.

---

## Pinning a skin in-game

To put a specific player's skin on a specific mob — without datapacks or the random roll — use the
command (op-only):

```
/playermob summon <displayName> [<pos>] [<friendliness>] [<fightFlight>]
```

- **`<displayName>`** — the username (or UUID) whose skin the mob wears. If it instead matches a
  **local-folder** skin name (a PNG in `config/playermob/skins`), the mob wears that local skin — see
  [[Skin Sources]].
- **`<pos>`** — where to spawn (vanilla coordinate syntax, e.g. `~ ~ ~` or `100 64 -200`). Defaults to
  the command source's position.
- **`<friendliness>` / `<fightFlight>`** — the mob's two locked traits, `0–10`. Optional; each defaults
  to a random roll. Because the position comes first, use `~ ~ ~` to set traits "here" — exactly like
  vanilla `/summon <entity> [pos] [nbt]`.

The mob appears immediately wearing a rolled skin, then flips to the named player's skin a moment later
once it resolves (or keeps the rolled skin if the name can't be resolved). Examples:

```
/playermob summon Notch
/playermob summon Dinnerbone ~ ~ ~ 9 2      # friendly (9), stands its ground (2)
/playermob summon jeb_ 100 64 -200
```

---

## For mod developers

Two public, server-side hooks in `games.brennan.playermob.compat` / `…skin`:

**Inject skins into the pool** — implement `SkinSource` and register it from your loader entry point
(guarded by `ModList.isLoaded("playermob")` / Fabric's equivalent):

```java
SkinSources.register(() -> List.of(
    new PlayerMobSkin("MyHero", "http://textures.minecraft.net/texture/abc…", SkinModel.WIDE)));
```

Return **fully-resolved** entries (real texture URL + arm model). Your skins are unioned with the
datapack pool (de-duplicated by URL). Call `SkinSources.refresh()` if your source's contents change.

**Resolve a name yourself** — if you want to build entries from usernames, use the same resolver the
datapack path uses (off-thread, cached, server-thread callback):

```java
PlayerSkinResolver.resolveAsync(server, "Notch", opt ->
    opt.ifPresent(r -> { /* r.url(), r.slim() — cache + supply via your SkinSource */ }));
```

Never block in `SkinSource.skins()` — resolve ahead of time and return from local state.

---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| No custom skins ever appear | By default only ~40 % of mobs use a pool skin — spawn a handful, or raise the [custom-skin chance](Skin-Sources#custom-skin-chance) (`/playermob skin chance 1.0`). Confirm the datapack is enabled and you ran `/reload`. |
| One entry never appears | Check the server log for `[playermob] skipping invalid skin …` (blank/missing fields) or, for a name entry, that it resolved (server online, name spelled right). |
| A `playerName` entry shows the default Steve/Alex | The name didn't resolve — unknown username, or the server has no internet. Use a `textureUrl` entry for offline packs. |
| Skin "pops in" a moment after spawn | Expected for name entries — the skin resolves asynchronously and applies when ready. |
| Reload count looks low | `[playermob] loaded N skin URL(s), M name(s) pending resolution` reports what was accepted — compare to how many files you shipped. |

---

## Under the hood

- Loader: [`PlayerMobSkinReloadListener`](https://github.com/bh679/playermob-mc/blob/main/src/main/java/games/brennan/playermob/skin/PlayerMobSkinReloadListener.java)
  (`SimpleJsonResourceReloadListener`, folder `playermob_skins`).
- Datapack schema/codec: [`PlayerMobSkinEntry`](https://github.com/bh679/playermob-mc/blob/main/src/main/java/games/brennan/playermob/skin/PlayerMobSkinEntry.java)
  + [`SkinModel`](https://github.com/bh679/playermob-mc/blob/main/src/main/java/games/brennan/playermob/skin/SkinModel.java).
- Name resolver: [`PlayerSkinResolver`](https://github.com/bh679/playermob-mc/blob/main/src/main/java/games/brennan/playermob/skin/PlayerSkinResolver.java).
- Registry / pool: [`PlayerMobSkinRegistry`](https://github.com/bh679/playermob-mc/blob/main/src/main/java/games/brennan/playermob/skin/PlayerMobSkinRegistry.java)
  (`pickRandom` is what `finalizeSpawn` calls).
- Modder seam: [`SkinSources`](https://github.com/bh679/playermob-mc/blob/main/src/main/java/games/brennan/playermob/compat/SkinSources.java)
  + [`SkinSource`](https://github.com/bh679/playermob-mc/blob/main/src/main/java/games/brennan/playermob/compat/SkinSource.java).

Want to pin a skin via NBT instead? The mob's `SkinTextureUrl` field carries a pre-resolved URL, or
`SkinPlayerName` resolves a player name for you (same as `/playermob summon`, but composable with any
other NBT in one `/summon` command) — see [[Spawning and NBT]].
