# Random Treasure Drop

Current release: **1.1.47**. Windows x64; **D2RLoader 1.4.1-beta / Plugin ABI 5**. Built with PluginSDK 0.5.0, pinned to `8d6bf3633554800f0f870d9ae84fc1935ce223a3`. Existing native byte/layout validation remains enabled.

Random Treasure Drop is a D2RLoader plugin that creates independently rolled bonus items from configured Treasure Class rows. The game's normal drop routine runs unchanged; a successful plugin roll creates one additional item at the source unit's location when available.

## Install

Automatic table setup is available in v1.1.43 and later. You need D2RLoader with Plugin ABI 5 support. In the standard mod layout, the loose game data is in `mods/<ModName>/<ModName>.mpq/data/`, where `<ModName>.mpq` is a directory. The mod must be writable if the installer needs to add missing tables.

1. Check which files your configuration needs using the table below. Keep the mod's existing loose files and reuse any originals already under `mods/<ModName>/d2rloader/plugins/basefiles-and-backups/basefiles/`. Use Ladik's Casc Viewer to extract missing originals from your installed game. For example, save `data/global/excel/treasureclassex.txt` from CASC as `basefiles/global/excel/treasureclassex.txt` (leave out the leading `data/`).
2. With the game closed, download the DLL from the [Releases page](https://github.com/MadMike616/random-treasure-drop/releases) and put it in `mods/<ModName>/d2rloader/plugins/`. First launch creates `d2rloader/config/random-treasure-drop.toml` automatically. Close the game, configure the desired item groups, and launch again. Keep your existing TOML when upgrading.
3. Start D2RLoader with the mod selected. If the log reports `first-run table setup complete`, exit and restart D2RLoader with the same mod so the game loads the copied tables. If the files were already in the mod, no setup restart is needed.

| File under `data/global/excel/` or `basefiles/global/excel/` | When it is needed |
| --- | --- |
| `treasureclassex.txt` | For every configured entry, including `any` and `desecrated`. |
| `weapons.txt`, `armor.txt`, `misc.txt` | Supply the tables containing the configured item codes or the items you want `type:` entries to choose from. |
| `itemtypes.txt` | Optional for `type:` entries. It allows matches through related child types. |
| `monstats.txt` | For `actboss`, including difficulty suffixes. |
| `superuniques.txt` | For `superunique`, including difficulty suffixes. |

The plugin prefers the mod's loose copy of each table and checks the mod's `data/global/excel/base/` folder before using the shared originals. It validates the entries against the available tables before copying anything. If a required input is missing, check the paths in the log, supply the file, and launch again. Use originals from the same game data your mod uses.

First-run table copies use the shared mod-install lock, so they wait for any other D2RLoader plugin installer using that lock to finish its backups and writes. The installer only creates missing files and leaves both the mod's existing tables and the shared originals untouched, so it creates no backups of existing files.

The automatically created TOML has one blank example group. It is ignored until configured. Copy its four settings and increment the number to add more groups.

## Configuration

Each numbered group has one or more item choices, an optional weight, a non-empty list of Treasure Class rows or special selectors, and an optional per-game limit toggle:

```toml
item1 = ["pk1", "pk2", "type:armo, unique"]
weight1 = 100
droptables_item1 = ["Example Treasure Class"]
once_per_game1 = true

item2 = ["type:swor, magic"]
weight2 = 10
droptables_item2 = ["actboss:normal", "Example Treasure Class"]
```

Replace the example item codes and row name with values available in the game's data. Every `itemN` needs a matching `droptables_itemN`. For compatibility, a single item can also use the older string form, such as `item1 = "pk1"`.

Use numbered groups from `1` through `10000`; the plugin supports up to 10000 groups.

`droptables_itemN` accepts either one quoted row name or special selector, or an array of them. Use an array when you want the plugin to choose among multiple configured entries.

- `itemN`: a non-empty array of item choices. Each choice is a three- or four-character item code present in the active mod's item tables, such as `"pk1"`, or an item type prefixed with `type:`, such as `"type:swor"`. The plugin does not filter item rows using the `spawnable` column. Add `, quality` inside the string to request a quality, for example `"type:armo, unique"`. Without a quality suffix, the item is normal. After a group's bonus-drop roll succeeds, the plugin chooses one array entry uniformly. If the chosen entry is a type, it can match items in equivalent child types and the plugin chooses a matching base item using its `rarity` value.
- Supported qualities are `lowquality` (also `inferior`), `normal`, `superior`, `magic`, `set`, `rare`, and `unique`.
- `weightN`: the extra item's weight in the bonus-drop calculation. It defaults to `1` and must be from `1` through `1000000`.
- `droptables_itemN`: one exact Treasure Class row name or special selector, or an array of them. Row names are matched without regard to letter case. For an array, the plugin first chooses one list entry uniformly. If that entry is a special selector, it then chooses one matching row uniformly from that selector's pool.
- `once_per_gameN`: optional boolean, defaulting to `false`. Set it to `true` to allow that numbered group to produce at most one bonus item during a game. The setting is tracked independently by entry number, so identical entries can each produce one item. A group is consumed only after its bonus item is successfully created; it resets when entering a new game.

The special selectors are:

| Selector | Rows included |
| --- | --- |
| `actboss` | Treasure Class rows referenced by the five act bosses. Rows containing `Desecrated` are excluded. |
| `superunique` | Treasure Class rows referenced by `superuniques.txt`. Rows containing `Desecrated` are excluded. |
| `desecrated` | Rows whose Treasure Class name contains `Desecrated`. |
| `any` | Every row in `TreasureClassEx.txt`, selected uniformly. |

Every special selector accepts `:normal`, `:nightmare`, or `:hell` to limit its pool to one difficulty. For `any`, the difficulty is inferred from the Treasure Class row name: `(N)` rows are Nightmare, `(H)` rows are Hell, and rows without either suffix are Normal. A selector without a difficulty suffix includes all difficulties. For example:

```toml
droptables_item1 = ["actboss:normal", "Example Treasure Class"]
droptables_item2 = ["any:hell"]
```

For each group, every entry in its list has an equal chance of selection. If `actboss:normal` is selected, one row is then selected from the Normal act-boss pool; `any:hell` selects one Hell row uniformly from all Treasure Class rows.

## Drop behavior

When a character enters a game, the plugin selects one row for each configured item group. It clears those selections and the per-entry usage limits when the character leaves the game. Each distinct evaluation of a selected row gets one independent bonus-drop roll per eligible matching group; the row's `Picks` value does not repeat that roll. Groups that select the same row roll independently. To avoid duplicate rewards when D2R repeats the same source callback, evaluations for the same source unit or exact source location and row within 250 milliseconds are treated as one event.

The bonus chance for a group is:

```text
weightN / (NoDrop + Prob1 + Prob2 + ... + Prob10 + weightN)
```

The plugin runs this calculation separately from the game's native drop calculation. A successful roll adds one item and never replaces or changes a native drop. If `itemN` contains multiple entries, one is chosen uniformly for each successful bonus roll. The selected entry's quality is passed to D2R when creating the item. For a selected item type, the plugin chooses among matching base items using their `rarity` weights.

The baseline uses the source row's static `NoDrop` and `Prob1` through `Prob10` values. D2R's runtime `/players` adjustment to `NoDrop` is not included in the bonus-drop calculation.

The bonus item is created at the source unit's ground location when its location data is valid. If that location cannot be read, the plugin tries the responsible player's location. Its quality defaults to Normal unless the selected item entry specifies another quality, and its level comes from the native drop routine, clamped to 1â€“99.

Logs confirm group selections and successful bonus drops. They never identify the selected Treasure Class row.

## Compatibility

Verified with D2R builds `3.3.93847` and `3.4.95032`. The plugin is built with D2RLoader PluginSDK 0.5.0 (Plugin ABI 5) and requires its lifecycle and data-table services. It does not gate loading on a specific D2R version; before installing the native drop hook, it checks expected game-code signatures and the Treasure Class table layout, and leaves the hook uninstalled if validation fails.

## Build

Build on Windows with CMake 3.29 or newer and the Visual Studio C++ and Windows SDK components:

```powershell
cmake -S . -B build -A x64
cmake --build build --config Release
```

The build fetches the pinned D2RLoader PluginSDK 0.5.0 revision. To build offline, configure with `RANDOM_TREASURE_DROP_LOCAL_SDK_DIR` set to a local PluginSDK checkout.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).


## Installation completion

After the configured tables have been validated and all required copies succeed,
setup records this token in the existing plugin TOML:

~~~toml
[installation]
schema_version = 1
complete = true
~~~

Later launches read the installed tables for normal drop behavior but skip base-file
setup and token writes. Existing loose tables are preserved. Failed or incomplete
setup leaves the token unset so the next launch can retry. The token is committed
under the shared mod-install lock, and the corresponding I Hate TOMLs copy is
updated when that integration is present.

Keep numbered item groups above the `[installation]` section so they remain
top-level TOML settings. If a completed installation loses a required table, restore
that file or close the game and set `complete = false` to rerun setup. Do the same
when new configuration entries need additional base files that have not been installed.


## Testing update 1.1.46

Indexes selected rules by Treasure Class row while preserving rule order, random rolls and table-revision checks. Built with the documented SDK 0.5.0 / Plugin ABI 5 interface. Native hook targets and expected-byte witnesses are unchanged. In-game verification is pending.

## Optional redistribution credit

If you redistribute this plugin or a modified version, credit to **MadMike** in your README or release description is appreciated. This credit is optional under the MIT License and is not an additional license condition. MIT's copyright and license notice requirements still apply.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.
