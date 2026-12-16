# FIB resources

[![Latest release](https://img.shields.io/github/v/release/eltobit0/fib-resources?label=pack)](https://github.com/eltobit0/fib-resources/releases/latest)

The resource pack, worldgen datapack and server files for the
[ForceItemBattle plugin](https://github.com/McPlayHDnet/ForceItemBattle).

## Setup

Take every file from the **same release**: a pack only matches the `unicodeItems.json` released with it.

| Release file | Goes to |
|---|---|
| `ForceItemBattle.zip` + `.sha1` | `server.properties`, see below |
| `unicodeItems.json` | `plugins/ForceItemBattle/` |
| `FIB_Worldgen.zip` | `plugins/ForceItemBattle/` (not the world's `datapacks/`) |

```properties
resource-pack=https://github.com/eltobit0/fib-resources/releases/download/<tag>/ForceItemBattle.zip
resource-pack-sha1=<contents of ForceItemBattle.zip.sha1>
```

Use the tag URL, not `releases/latest/download/`, or the hash stops matching on the next release.

Optional: `seeds/` goes to `plugins/ForceItemBattle/seeds/` for `/reset <biome>`, and `config.yml`
is a ready-made plugin config.

## Contents

| Path | What |
|---|---|
| `ForceItemBattle/` | Resource pack: item icons for the bossbar, tab and chat; custom item models |
| `FIB_Worldgen/` | Datapack: the Antimatter dimension and structures, End changes, loot tables |
| `unicodeItems.json` | Which glyph is which item (generated) |
| `pack-overrides/` | Custom icons the asset sync must not overwrite |
| `seeds/` | Seed pools per biome |
| `scripts/` | What the workflows run |
